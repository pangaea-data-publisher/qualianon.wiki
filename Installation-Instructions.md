For recommended system requirements see [[System Requirements]]
### Versions 1.5.0 and above

-   Install Java17 JDK from amazon.
    -   For [Windows x64
        version](https://corretto.aws/downloads/latest/amazon-corretto-17-x64-windows-jdk.msi)
    -   OR [Versions for other
        OS](https://docs.aws.amazon.com/corretto/latest/corretto-17-ug/windows-install.html) +
        troubleshooting instructions
    -   Newer versions of Amazon Corretto also work (tested with versions up to 24)
-   Download qualianon-1.X.X.jar from
    -   For version=1.5.0 [Internal Github
        repo](https://github.com/pangaea-data-publisher/quali-anon/releases/tag/1.5.0)
        , may request access from Tom Nicolai or Egor Gordeev .
    -   For version\>=1.5.0 from [Public Github
        repo](https://github.com/pangaea-data-publisher/qualianon/releases)
        .
-   Place your .jar file to some folder with unrestricted system
    permissions. E.g.
    *C:\\Users\\`<YourUsername>`\\Documents\\Qualianon*.
    Optionally create Desktop shortcut

### Versions below 1.5.0
-   Install Java8 JDK , Update 431 [from
    oracle](https://www.java.com/en/download/)
-   Download jar file from from [Public Github
    repo](https://github.com/pangaea-data-publisher/qualianon/releases)
-   Place your .jar file to some folder with unrestricted system
    permissions. E.g.
    *C:\\Users\\`<YourUsername>`\\Documents\\Qualianon*.
    Optionally create Desktop shortcut

## Java-related Questions 

### What is JDK and why is it required

In simple terms, Java Development Kit (JDK) acts as a middleman between
qualianon.jar and your system, e.g. processor by translating programm\'s
instructions to the language your particular process and operation
system can understand.

### Why was Java8 updated to Java17 
Qualianon from versions 1.5.0 and higher relies on Java17 instead of
Java8. This update enhances security, performance and provides access to
the latest and therefore more secure versions of java libraries. 

### Versions \<1.5.0 and versions \>= 1.5.0 on one system
To be able to use versions for Java8(v\<1.5.0) and Java17 (v\>=1.5.0)

-   Both[Java17](https://corretto.aws/downloads/latest/amazon-corretto-17-x64-windows-jdk.msi)
    and [Java8](https://www.java.com/en/download/) JDKs should be
    installed on the system.
-   Select particular JDK for corresponding version. Java(TM) for
    (v\<1.5.0) and OpenJDK for (v\>=1.5.0)

![Qualianon](https://github.com/user-attachments/assets/177e49ca-5d4f-4c04-83ec-93fb7362b3c4)

