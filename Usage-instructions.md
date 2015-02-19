Note that package installation via NuGet is covered in the README.md file in the repository root.

## Basic installation

After installing Nancy.AspNet.WebSockets, you need to modify your Web.config file to use
a special HTTP handler. Nancy modifies Web.config to insert the following handler:

    <system.webServer>
      <handlers>
        <add name="Nancy" verb="*" type="Nancy.Hosting.Aspnet.NancyHttpRequestHandler" path="*" />
      </handlers>
    </system.webServer>

(It also modifies `<system.web>`, but since IIS 7.5 is required for WebSocket support, that
section is irrelevant.)

Change the type of the Nancy handler to `Nancy.AspNet.WebSockets.WebSocketAwareHttpHandler`. You should now have:

    <system.webServer>
      <handlers>
        <add name="Nancy" verb="*" type="Nancy.AspNet.WebSockets.WebSocketAwareHttpHandler" path="*" />
      </handlers>
    </system.webServer>

## Custom HTTP handler

The basic installation assumes that you use the default Nancy HTTP handler. If you use a custom handler, you
need make additional changes to Web.Config. Start by inserting the following as the first child of the `<configuration>` element in Web.Config:

    <configSections>
      <section name="naws" type="Nancy.AspNet.WebSockets.Config.NawsSection"/>
    </configSections>

And then add this last:

    <naws>
      <httpHandler type="Custom.Handler.Type, Custom.Handler.Assembly"/>
    </naws>

Note that the type in the `naws/httpHandler` element must be assembly-qualified.

## Creating a WebSocket endpoint

To create a WebSocket endpoint, the Nancy module must extend `WebSocketNancyModule`. Inside the module
constructor, define the endpoint as follows:

    WebSocket["/somepath"] = _ => CreateWebSocketHandler();

Unlike other endpoint definitions, this one requires that the return value (in this case, the return value of
`CreateWebSocketHandler` implements the `IWebSocketHandler` interface.

### IWebSocketHandler

The `IWebSocketHandler` interface defines the following methods:

* `OnOpen(IWebSocketClient)` - invoked when a client makes a successful WebSocket connection. The argument allows the handler to communicate with the client.
* `OnMessage(string)` - invoked when the client sends a text message.
* `OnData(byte[])` - invoked when the client sends binary data.
* `OnClose()` - invoked when the client closes the connection.
* `OnError()` - invoked when an unspecified error occurs.

### IWebSocketClient

The `IWebSocketClient` interface is used to communicate with the client. It defines the following methods:

* `Send(string)` - sends a text message to the client.
* `Send(byte[])` - sends binary data to the client.
* `Close()` - closes the connection to the client.

## Pipeline details

Due to the nature of WebSockets and how WebSocket support has been implemented in this library, 
the *after* pipeline should not be used. The handler is wrapped inside a special response object
that is picked up by the HTTP handler. Modification of this response object leads to undefined
behavior (i.e., probably a crash).

The *before* pipeline can be used normally, however, for example to do authentication.
