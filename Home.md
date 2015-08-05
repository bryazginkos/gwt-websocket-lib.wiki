Welcome to the gwt-websocket-lib wiki!

## How to easy use websocket protocol (json) by gwt? 

Let me show a simple example. Client sends a simple number to server, Server sometimes sends a simple string.
Client must know how to:
* send message (number)
* subsribe to server messages
* handle server message (string)

## Step by step:
0)Ensure, that your server uses json data to communicate by websocket protocol
1)add this library to project dependencies 

Gradle: 

    compile group: 'ru.kosdev.gwtwebsocket', name: 'gwtwebsocket', version: '1.0'
Maven:

    <dependency>
	<groupId>ru.kosdev.gwtwebsocket</groupId>
	<artifactId>gwtwebsocket</artifactId>
	<version>1.0</version>
    </dependency> 

2)add this line to your gwt.xml file
`<inherits name="ru.kos.gwtwebsocket.WebSocket"/>`

3)Create dto interfaces for representing tranfer data

`public interface ClientData { Integer getA(); void setA(Integer a);}`

`public interface ServerData { String getStr(); void setStr(String str);}`

4)Create GWT Factory for transfer data

    public interface DtoFactory extends AutoBeanFactory {
        AutoBean<ClientData> clientData();
        AutoBean<ServerData> serverData();
    }

5)Create configuration object for webscoket:

    WSConfiguration<ClientInfo, ServerInfo> wsConfiguration = new WSConfiguration<ClientInfo, ServerInfo>()
                .withUrl("http://127.0.0.1:8080/websocketservice")  //ws url
                .withSubscribeUrl("/topic/info")                   //url to subsribe
                .withGClass(ServerData.class)                      //class to Get data from server
                .withSClass(ClientData.class)                      //class to Send data to server
                .withAutoBeanFactory(GWT.<DtoFactory>create(DtoFactory.class))
                .withCallback(new WSCallback<ServerInfo>() {
                    @Override
                    public void onMessage(ServerData serverData) {
                        Window.alert(serverData.getStr());
                    }
                });

6)Create component with your configuration and connect to server:

    WSComponent<ClientData, ServerData> wsComponent = new WSComponent<>(wsConfiguration);
    wsComponent.connect();

7)Use it!

    wsComponent.send("app/say", new ClientData());

All server messages will be handled by callback from configuration.
