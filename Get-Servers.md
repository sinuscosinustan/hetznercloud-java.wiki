### Get Servers

## Get all Servers

To get all Servers from your project, you'll need to use ``HetznerCloudAPI#getServers``.

An example to print all Server IDs and the name:

```Java
for (Server server : cloudAPI.getServers().getServers()) {
  System.out.println(server.getId() + " " + server.getName());
}
```

## Get Server by name

To get a Server with the name, the method named ``HetznerCloudAPI#getServerByName``.

An example to print the Server ID:

```Java
for (Server server : cloudAPI.getServerByName(serverName).getServers()) {
  System.out.println(server.getId));
}
```

## Get Server by ID

To get a Server by ID, you'll need to use ``HetznerCloudAPI#getServerById``.

An example to print the Server name:

```Java
System.out.println(cloudAPI.getServerById(502586L).getServer().getName());
```