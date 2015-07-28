Welcome to the gwt-websocket-lib wiki!

## How to easy use websocket protocol by gwt? 

Let me show a simple example. Client sends a simple number to server, Server sometimes sends a simple string.
Client must know how to:
* send message (number)
* subsribe to server messages
* handle server message (string)

## Step by step:

1)add this library to project dependencies

2)add this line to your gwt.xml file
`<inherits name="ru.kos.gwtwebsocket.WebSocket"/>`

3)Create dto interfaces

`
public interface ClientData {
    Integer getA();
    void setA(Integer a);
}
public interface ServerData {
    String getStr();
    void setStr(String str);
}
`


WSConfiguration<ClientInfo, ServerInfo> wsConfiguration = new WSConfiguration<ClientInfo, ServerInfo>()
                .withUrl("http://127.0.0.1:8080/websocketservice")
                .withSubscribeUrl("/topic/info")
                .withGClass(ServerInfo.class)
                .withSClass(ClientInfo.class)
                .withAutoBeanFactory(GWT.<DtoFactory>create(DtoFactory.class))
                .withCallback(new WSCallback<ServerInfo>() {
                    @Override
                    public void onMessage(ServerInfo serverInfo) {
                        String msg = serverInfo.getProblem() + "=" + serverInfo.getResult();
                        msg += " " + serverInfo.getServerAddInfo().getTime();
                        Window.alert(msg);
                    }
                });