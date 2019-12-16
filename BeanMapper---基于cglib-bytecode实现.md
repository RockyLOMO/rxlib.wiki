[cglib性能参考](https://yq.aliyun.com/articles/14958)
```java
//因为有default method，暂不支持abstract class
interface PersonMapper {
    PersonMapper INSTANCE = BeanMapper.getInstance().define(PersonMapper.class);

    //该interface下所有map方法的执行flags
    default FlagsEnum<BeanMapFlag> getFlags() {
        return BeanMapFlag.LogOnNotAllMapped.flags();
    }

    class DateToIntConvert implements BeanMapConverter<Date, Integer> {
        @Override
        public Integer convert(Date sourceValue, Class<Integer> targetType, String propertyName) {
            return (int) (sourceValue.getTime() - DateTime.BaseDate.getTime());
        }
    }

    @Mapping(target = "gender", ignore = true)
    @Mapping(source = "name", target = "info", trim = true, format = "a%sb")
    @Mapping(target = "kids", defaultValue = "1024", nullValueStrategy = NullValueMappingStrategy.SetToDefault)
    @Mapping(target = "birth", converter = DateToIntConvert.class)
    TargetBean toTarget(PersonBean source);

    @Mapping(target = "gender", ignore = true)
    @Mapping(source = "name", target = "info", trim = true, format = "a%sb")
    @Mapping(target = "kids", nullValueStrategy = NullValueMappingStrategy.Ignore)
    @Mapping(target = "birth", converter = DateToIntConvert.class)
    default TargetBean toTargetWith(PersonBean source, TargetBean target) {
        target.setKids(10L);//自定义默认值，先执行默认方法再copy properties
        return target;
    }
}

@Test
public void defineMapBean() {
    PersonBean f = new PersonBean();
    f.setIndex(2);
    f.setName("王湵范");
    f.setAge(6);
    f.setBirth(new DateTime(2020, 2, 20));
    f.setGender(PersonGender.Boy);
    f.setMoney(200L);

    //定义用法
    TargetBean result = PersonMapper.INSTANCE.toTarget(f);
    System.out.println(toJsonString(f));
    System.out.println(toJsonString(result));

    result = new TargetBean();
    PersonMapper.INSTANCE.toTargetWith(f, result);
    System.out.println(toJsonString(f));
    System.out.println(toJsonString(result));
}

@Test
public void normalMapBean() {
    PersonBean f = new PersonBean();
    f.setIndex(2);
    f.setName("王湵范");
    f.setAge(6);
    f.setBirth(new DateTime(2020, 2, 20));
    f.setGender(PersonGender.Boy);
    f.setMoney(200L);
    TargetBean t = new TargetBean();
    t.setKids(10L);

    //普通用法，属性名一致
    BeanMapper mapper = BeanMapper.getInstance();
//    mapper.map(f, t, BeanMapFlag.ThrowOnAllMapFail.flags());  //target对象没有全部set或ignore则会抛出异常，提醒开发是否漏设置属性
    mapper.map(f, t, BeanMapFlag.LogOnAllMapFail.flags());  //target对象没有全部set或ignore则会记录WARN日志：Map PersonBean to TargetBean missed properties: kids, info, luckyNum
    System.out.println(toJsonString(f));
    System.out.println(toJsonString(t));
}
```

思路实现参考
```xml
        <dependency>
            <groupId>org.mapstruct</groupId>
            <artifactId>mapstruct</artifactId>
            <version>${mapstruct.version}</version>
        </dependency>
        <dependency>
            <groupId>org.mapstruct</groupId>
            <artifactId>mapstruct-processor</artifactId>
            <version>${mapstruct.version}</version>
            <scope>provided</scope>
        </dependency>
```