```java
@Test
public void runNEvent() {
    UserManagerImpl mgr = new UserManagerImpl();
    PersonInfo p = new PersonInfo();
    p.id = 1;
    p.name = "rx";
    p.age = 6;

    BiConsumer<UserManager, UserEventArgs> a = (s, e) -> System.out.println("a:" + e);
    BiConsumer<UserManager, UserEventArgs> b = (s, e) -> System.out.println("b:" + e);

    mgr.onAddUser = a;
    mgr.addUser(p);  //触发事件（a执行）

    mgr.onAddUser = combine(mgr.onAddUser, b);
    mgr.addUser(p); //触发事件（a, b执行）

    mgr.onAddUser = remove(mgr.onAddUser, b);
    mgr.addUser(p); //触发事件（b执行）
}
```