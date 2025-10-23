# JTDesktop - J2ME Runtime for Desktop

[![](https://jitpack.io/v/kitakeyos2003/JTDesktop.svg)](https://jitpack.io/#kitakeyos2003/JTDesktop)
[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)

A Java library that brings J2ME (Java 2 Micro Edition) applications to desktop platforms. JTDesktop provides a complete J2ME MIDP-2.0 runtime environment, allowing legacy mobile applications to run seamlessly as Java Swing desktop applications.

## Table of Contents

- [What is JTDesktop?](#what-is-jtdesktop)
- [Features](#features)
- [Installation](#installation)
- [Quick Start](#quick-start)
- [Usage Guide](#usage-guide)
- [API Reference](#api-reference)
- [Examples](#examples)
- [Building from Source](#building-from-source)
- [Contributing](#contributing)
- [License](#license)

## What is JTDesktop?

JTDesktop is a J2ME emulator/runtime that enables J2ME MIDlets (mobile applications) to run on desktop computers. Unlike simple converters, JTDesktop provides a **complete implementation** of the J2ME APIs, including:

- Full LCDUI (User Interface) support
- Networking capabilities (HTTP, Sockets, Datagrams)
- Persistent storage (Record Management System)
- Media playback
- Game Canvas and sprite support
- And more...

This makes it perfect for:
- Migrating legacy J2ME applications to desktop platforms
- Testing and debugging J2ME applications on desktop
- Educational purposes and J2ME development
- Preserving classic mobile games and applications

## Features

### Core J2ME APIs

- **LCDUI (javax.microedition.lcdui)** - Complete UI framework
  - High-level UI: `Form`, `List`, `Alert`, `TextBox`
  - Low-level graphics: `Canvas`, `Graphics`, `Image`
  - Form items: `TextField`, `ChoiceGroup`, `Gauge`, `DateField`, `StringItem`
  - Game support: `GameCanvas`, `Sprite`, `TiledLayer`, `LayerManager`

- **CLDC I/O (javax.microedition.io)** - Generic Connection Framework
  - `HttpConnection` - HTTP/HTTPS requests
  - `SocketConnection` - TCP sockets
  - `DatagramConnection` - UDP datagrams
  - `ServerSocketConnection` - TCP server sockets

- **RMS (javax.microedition.rms)** - Persistent Storage
  - `RecordStore` - Key-value database
  - Record filtering and enumeration
  - Data persistence across sessions

- **Media API (javax.microedition.media)** - Audio Support
  - Audio playback (WAV, MIDI, MP3)
  - Tone generation
  - Media player controls

### Technical Features

- MIDP 2.0 compatible
- Swing-based rendering
- Thread-safe architecture
- Cross-platform (Windows, macOS, Linux)
- No native dependencies
- Lightweight and easy to integrate

## Installation

### Using Maven

Add the JitPack repository to your `pom.xml`:

```xml
<repositories>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>
```

Add the dependency:

```xml
<dependency>
    <groupId>com.github.kitakeyos2003</groupId>
    <artifactId>JTDesktop</artifactId>
    <version>0.0.4-alpha</version>
</dependency>
```

### Using Gradle

```gradle
repositories {
    maven { url 'https://jitpack.io' }
}

dependencies {
    implementation 'com.github.kitakeyos2003:JTDesktop:0.0.4-alpha'
}
```

### Manual Installation

Download the JAR file from [releases](https://github.com/kitakeyos2003/JTDesktop/releases) and add it to your project's classpath.

## Quick Start

### Step 1: Create a MIDlet

Create a class that extends `javax.microedition.midlet.MIDlet`:

```java
import javax.microedition.midlet.MIDlet;
import javax.microedition.lcdui.Display;
import javax.microedition.lcdui.Form;
import javax.microedition.lcdui.StringItem;

public class HelloMIDlet extends MIDlet {
    private Display display;

    protected void startApp() {
        display = Display.getDisplay(this);

        Form form = new Form("Hello JTDesktop");
        form.append(new StringItem("Welcome!", "This is a J2ME application running on desktop."));

        display.setCurrent(form);
    }

    protected void pauseApp() {
        // Called when the MIDlet is paused
    }

    protected void destroyApp(boolean unconditional) {
        // Called when the MIDlet is destroyed
    }
}
```

### Step 2: Create Main Launcher

Create a main class to launch your MIDlet:

```java
import com.barteo.emulator.app.Application;

public class Main {
    public static void main(String[] args) {
        Application app = new Application(
            "Hello Application",    // Window title
            HelloMIDlet.class,      // Your MIDlet class
            (short) 400,            // Window width
            (short) 600,            // Window height
            "/icon.png",            // Icon path (optional, can be null)
            args                    // Command line arguments
        );
        app.start();
    }
}
```

### Step 3: Run

Compile and run your `Main` class. A Swing window will appear running your J2ME application!

## Usage Guide

### Working with Display and UI

The `Display` class is the central manager for UI components:

```java
protected void startApp() {
    Display display = Display.getDisplay(this);

    // Create a form
    Form form = new Form("My Form");
    form.append("Hello World!");
    form.append(new TextField("Name:", "", 20, TextField.ANY));
    form.append(new Gauge("Progress:", false, 100, 50));

    // Show the form
    display.setCurrent(form);
}
```

### Using Canvas for Custom Graphics

For games or custom graphics, use `Canvas`:

```java
import javax.microedition.lcdui.Canvas;
import javax.microedition.lcdui.Graphics;

public class MyCanvas extends Canvas {
    protected void paint(Graphics g) {
        // Clear screen with white
        g.setColor(0xFFFFFF);
        g.fillRect(0, 0, getWidth(), getHeight());

        // Draw red rectangle
        g.setColor(0xFF0000);
        g.fillRect(50, 50, 100, 100);

        // Draw text
        g.setColor(0x000000);
        g.drawString("Hello Canvas!", 10, 10, Graphics.TOP | Graphics.LEFT);
    }

    protected void keyPressed(int keyCode) {
        // Handle keyboard input
        int action = getGameAction(keyCode);
        if (action == UP) {
            // Move up
        }
        repaint();
    }
}
```

Then use it in your MIDlet:

```java
protected void startApp() {
    Display display = Display.getDisplay(this);
    display.setCurrent(new MyCanvas());
}
```

### Persistent Storage with RecordStore

Save and load data using the Record Management System:

```java
import javax.microedition.rms.RecordStore;

// Save data
try {
    RecordStore rs = RecordStore.openRecordStore("mydata", true);
    String data = "Hello World";
    byte[] bytes = data.getBytes();
    rs.addRecord(bytes, 0, bytes.length);
    rs.closeRecordStore();
} catch (Exception e) {
    e.printStackTrace();
}

// Load data
try {
    RecordStore rs = RecordStore.openRecordStore("mydata", false);
    if (rs.getNumRecords() > 0) {
        byte[] bytes = rs.getRecord(1); // Record IDs start at 1
        String data = new String(bytes);
        System.out.println("Loaded: " + data);
    }
    rs.closeRecordStore();
} catch (Exception e) {
    e.printStackTrace();
}
```

### Networking with HTTP

Make HTTP requests using the Generic Connection Framework:

```java
import javax.microedition.io.Connector;
import javax.microedition.io.HttpConnection;
import java.io.InputStream;

try {
    HttpConnection conn = (HttpConnection) Connector.open("http://example.com/api");
    conn.setRequestMethod(HttpConnection.GET);

    int responseCode = conn.getResponseCode();
    if (responseCode == HttpConnection.HTTP_OK) {
        InputStream is = conn.openInputStream();
        // Read response...
        is.close();
    }
    conn.close();
} catch (Exception e) {
    e.printStackTrace();
}
```

### Handling Commands and Events

Add interactive buttons and handle events:

```java
import javax.microedition.lcdui.*;

protected void startApp() {
    Display display = Display.getDisplay(this);

    Form form = new Form("Menu");
    Command exitCmd = new Command("Exit", Command.EXIT, 1);
    Command okCmd = new Command("OK", Command.OK, 1);

    form.addCommand(exitCmd);
    form.addCommand(okCmd);

    form.setCommandListener(new CommandListener() {
        public void commandAction(Command c, Displayable d) {
            if (c == exitCmd) {
                notifyDestroyed();
            } else if (c == okCmd) {
                // Handle OK
            }
        }
    });

    display.setCurrent(form);
}
```

## API Reference

### com.barteo.emulator.app.Application

The main entry point for launching MIDlets.

**Constructor:**
```java
public Application(String name,
                   Class<? extends MIDlet> midlet,
                   short width,
                   short height,
                   String icon,
                   String[] args)
```

**Parameters:**
- `name` - Window title
- `midlet` - Your MIDlet class (must extend `javax.microedition.midlet.MIDlet`)
- `width` - Window width in pixels
- `height` - Window height in pixels
- `icon` - Path to icon resource (can be `null`)
- `args` - Command line arguments

**Methods:**
- `void start()` - Starts the application and shows the window
- `void setManifest(String manifest)` - Sets JAD manifest file path (optional)

### javax.microedition.midlet.MIDlet

The base class for all J2ME applications.

**Lifecycle Methods (must implement):**
```java
protected abstract void startApp() throws MIDletStateChangeException;
protected abstract void pauseApp();
protected abstract void destroyApp(boolean unconditional) throws MIDletStateChangeException;
```

**Utility Methods:**
```java
public final String getAppProperty(String key)
public final void notifyDestroyed()
public final void notifyPaused()
public final boolean platformRequest(String URL)
public final void resumeRequest()
```

## Examples

### Example 1: Simple Game

```java
import javax.microedition.midlet.MIDlet;
import javax.microedition.lcdui.*;

public class SimpleGame extends MIDlet {
    protected void startApp() {
        Display.getDisplay(this).setCurrent(new GameScreen());
    }

    protected void pauseApp() {}
    protected void destroyApp(boolean unconditional) {}
}

class GameScreen extends Canvas implements Runnable {
    private int x = 100, y = 100;
    private boolean running = true;

    public GameScreen() {
        new Thread(this).start();
    }

    protected void paint(Graphics g) {
        g.setColor(0xFFFFFF);
        g.fillRect(0, 0, getWidth(), getHeight());

        g.setColor(0xFF0000);
        g.fillRect(x, y, 20, 20);
    }

    protected void keyPressed(int keyCode) {
        int action = getGameAction(keyCode);
        switch (action) {
            case UP:    y -= 5; break;
            case DOWN:  y += 5; break;
            case LEFT:  x -= 5; break;
            case RIGHT: x += 5; break;
        }
        repaint();
    }

    public void run() {
        while (running) {
            try { Thread.sleep(30); } catch (Exception e) {}
        }
    }
}
```

### Example 2: Data Entry Form

```java
import javax.microedition.midlet.MIDlet;
import javax.microedition.lcdui.*;

public class FormExample extends MIDlet implements CommandListener {
    private Display display;
    private Form form;
    private TextField nameField;
    private TextField emailField;
    private ChoiceGroup genderGroup;
    private Command saveCmd;
    private Command exitCmd;

    protected void startApp() {
        display = Display.getDisplay(this);

        form = new Form("User Registration");

        nameField = new TextField("Name:", "", 30, TextField.ANY);
        emailField = new TextField("Email:", "", 50, TextField.EMAILADDR);
        genderGroup = new ChoiceGroup("Gender:", Choice.EXCLUSIVE);
        genderGroup.append("Male", null);
        genderGroup.append("Female", null);

        form.append(nameField);
        form.append(emailField);
        form.append(genderGroup);

        saveCmd = new Command("Save", Command.OK, 1);
        exitCmd = new Command("Exit", Command.EXIT, 1);

        form.addCommand(saveCmd);
        form.addCommand(exitCmd);
        form.setCommandListener(this);

        display.setCurrent(form);
    }

    public void commandAction(Command c, Displayable d) {
        if (c == saveCmd) {
            String name = nameField.getString();
            String email = emailField.getString();
            int gender = genderGroup.getSelectedIndex();

            Alert alert = new Alert("Saved",
                "Name: " + name + "\nEmail: " + email,
                null, AlertType.INFO);
            display.setCurrent(alert, form);
        } else if (c == exitCmd) {
            notifyDestroyed();
        }
    }

    protected void pauseApp() {}
    protected void destroyApp(boolean unconditional) {}
}
```

### Example 3: HTTP Request

```java
import javax.microedition.midlet.MIDlet;
import javax.microedition.lcdui.*;
import javax.microedition.io.*;
import java.io.*;

public class NetworkExample extends MIDlet implements CommandListener {
    private Display display;
    private Form form;
    private Command fetchCmd;

    protected void startApp() {
        display = Display.getDisplay(this);
        form = new Form("Network Example");

        fetchCmd = new Command("Fetch Data", Command.OK, 1);
        form.addCommand(fetchCmd);
        form.setCommandListener(this);

        display.setCurrent(form);
    }

    public void commandAction(Command c, Displayable d) {
        if (c == fetchCmd) {
            new Thread(new Runnable() {
                public void run() {
                    fetchData();
                }
            }).start();
        }
    }

    private void fetchData() {
        try {
            HttpConnection conn = (HttpConnection) Connector.open("http://example.com");
            conn.setRequestMethod(HttpConnection.GET);

            int code = conn.getResponseCode();
            if (code == HttpConnection.HTTP_OK) {
                InputStream is = conn.openInputStream();
                ByteArrayOutputStream baos = new ByteArrayOutputStream();

                int ch;
                while ((ch = is.read()) != -1) {
                    baos.write(ch);
                }

                String response = new String(baos.toByteArray());

                Alert alert = new Alert("Success", response, null, AlertType.INFO);
                display.setCurrent(alert, form);

                is.close();
            }
            conn.close();
        } catch (Exception e) {
            Alert alert = new Alert("Error", e.getMessage(), null, AlertType.ERROR);
            display.setCurrent(alert, form);
        }
    }

    protected void pauseApp() {}
    protected void destroyApp(boolean unconditional) {}
}
```

## Building from Source

Requirements:
- JDK 8 or higher
- Maven 3.x

```bash
# Clone the repository
git clone https://github.com/kitakeyos2003/JTDesktop.git
cd JTDesktop

# Build with Maven
mvn clean package

# The JAR will be in target/ directory
```

## Project Structure

```
JTDesktop/
├── src/main/java/
│   ├── com/barteo/emulator/        # Public API
│   ├── javax/microedition/         # J2ME APIs (MIDP 2.0)
│   │   ├── lcdui/                  # UI components
│   │   ├── midlet/                 # MIDlet framework
│   │   ├── io/                     # Networking
│   │   ├── rms/                    # Record Store
│   │   └── media/                  # Audio/Media
│   └── org/microemu/               # Emulator implementation
│       ├── app/                    # Application core
│       ├── device/                 # Device abstraction
│       └── cldc/                   # CLDC implementations
└── pom.xml
```

## Contributing

Contributions are welcome! Please feel free to submit pull requests or open issues for bugs and feature requests.

### How to Contribute

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

Please ensure your code follows the existing style and includes appropriate tests.

## License

This project is licensed under the Apache License 2.0. See the [LICENSE](LICENSE) file for details.

## Acknowledgments

This project builds upon J2ME technology and provides a bridge to keep legacy applications alive in the modern desktop era.

## Support

- **Issues**: [GitHub Issues](https://github.com/kitakeyos2003/JTDesktop/issues)
- **Discussions**: [GitHub Discussions](https://github.com/kitakeyos2003/JTDesktop/discussions)

---

Made with passion for preserving J2ME applications and making them accessible on modern platforms.
