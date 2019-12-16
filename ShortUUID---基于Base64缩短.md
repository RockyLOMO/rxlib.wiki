```java
    @Test
    public void suid() {
        String d = "wyf520";
        SUID suid = SUID.compute(d);
        System.out.println(suid.toString());

        SUID valueOf = SUID.valueOf(suid.toString());
        System.out.println(valueOf.toString());

        assert suid.equals(valueOf);

        Set<SUID> set = new HashSet<>();
        int len = 100000;  //1530ms
        invoke(() -> {
            for (int i = 0; i < len; i++) {
                SUID suid1 = SUID.randomSUID();
                System.out.println(suid1.toString());
                set.add(suid1);

                assert SUID.valueOf(suid1.toString()).equals(suid1);
            }
        });
        assert set.size() == len;
    }

    @SneakyThrows
    private void invoke(Action action) {
        Stopwatch stopwatch = Stopwatch.createStarted();
        action.invoke();
        System.out.println(stopwatch.elapsed(TimeUnit.MILLISECONDS) + "ms");
    }
```