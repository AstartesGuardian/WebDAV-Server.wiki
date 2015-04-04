# Quick start guide


***

    HTTPServerSettings settings = new HTTPServerSettings(
      "WebDAV Server",
      HTTPCommand.getStandardCommands(),
      StandardResourceManager.class,
      "<my folder>"
    );
    
    HTTPServer s = new HTTPServer(1700, settings);
    s.run(); // Run the server