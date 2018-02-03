# Create Server

To create a Server, you'll have to build an Object ``RequestServer``.

An example to create a Server and to print the IPv4 and `root` Password:

```Java
RequestServer requestServer = RequestServer.builder()
                .name("cx11-02.api.cloud.tomsdevsn.me")
                .serverType("cx11")
                .location("fsn1")
                .image("ubuntu-16.04")
                .startAfterCreate(true)
                .sshKeys(Arrays.asList(2991L)) // optional
                .build();

ResponseServer responseServer = cloudAPI.createServer(requestServer);

System.out.println(responseServer.getServer().getPublicNet().getIpv4().getIp());
System.out.println(reponseServer.getRootPassword());
```