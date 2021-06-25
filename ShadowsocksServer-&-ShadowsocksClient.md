```java
    @SneakyThrows
    @Test
    public void ssProxy() {
        SocksConfig backConf = new SocksConfig(1082);
        SocksProxyServer backSvr = new SocksProxyServer(backConf);

        DnsServer frontDnsSvr = new DnsServer(853);
        UnresolvedEndpoint loopbackDns = new UnresolvedEndpoint("127.0.0.1", 53);

        ShadowsocksConfig config = new ShadowsocksConfig(Sockets.parseEndpoint("127.0.0.1:1081"),
                CipherKind.AES_128_GCM.getCipherName(), "123456");
        ShadowsocksServer server = new ShadowsocksServer(config, dstEp -> {
            if (dstEp.equals(loopbackDns)) {
                return new DirectUpstream(new UnresolvedEndpoint(dstEp.getHost(), 853));
            }
            return new Socks5Upstream(dstEp, backConf, new AuthenticEndpoint("127.0.0.1:1082"));
        });

        ShadowsocksClient client = new ShadowsocksClient(1080, config);

        System.in.read();
    }
```