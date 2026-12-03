# 設定 Java Maven 專案

您將安裝 Domino REST API 依賴項，設定 `pom.xml` 和 Maven 標準目錄結構。手動步驟如下所述。您的 IDE 可能有一些自動化功能可以更快地完成工作。

## 先決條件 {: #prerequisites}

- 您需要安裝相符的 JDK，因為 Domino 不附帶 JDK；
    - Domino 12 使用 Java 8
    - Domino 14 使用 Java 17
    - Domino 14.5 使用 Java 21
- Apache [Maven](https://maven.apache.org/) 最新 3.9 版本
- 版本控制方面，本教學假設使用 Git。
- 一個 IDE，但如果您知道如何退出 `vi`，也可以使用它

安裝 JDK 時請小心，它可能有授權要求，例如 Oracle 版本，因此請堅持使用 OpenJDK。

## 尋找並安裝 DRAPI 依賴項 {: #locate-and-install-drapi-dependencies}

Maven 在編譯時依賴於 `~/.m2` 目錄結構中的依賴項，因此您需要手動將 DRAPI 的 jar 檔案安裝到那裡，因為它們沒有發布到 Maven central，無法自動下載。

找到 DRAPI 安裝目錄並進入該目錄。它通常類似於 `/opt/hcl/keep` 或 `C:\Program files\HCL\restapi`。確保您看到以下檔案：

- keep-core-\*.jar
- keep-extension-\*.jar
- keep-core-\*-javadoc.jar
- keep-extension-\*-javadoc.jar

其中 `*` 代表內部組建編號，例如 DRAPI v1.1.2 的 `1.38.0`。

!!! tip "您可以使用安裝程式"

    取得檔案的一種簡單方法是使用參數 `-a -n -s` [執行安裝程式](../installconfig/index.md)，將檔案「安裝」到暫存目錄。確保您擁有與您的 Domino 版本相符的安裝程式。

使用此指令（所有作業系統）將 jar 安裝到 `~/.m2`：

```bash
mvn install:install-file -dfile=keep-core-1.38.0.jar
mvn install:install-file -dfile=keep-core-1.38.0-javadoc.jar
mvn install:install-file -dfile=keep-extension-1.38.0.jar
mvn install:install-file -dfile=keep-extension-1.38.0-javadoc.jar
```

## 建立目錄結構 {: #create-the-directory-structure}

將所有程式碼儲存在 `~/Code`（Windows 為 `%HOME%\Code`）中。不要將受版本控制的檔案放在 `Documents` 或 `Desktop` 資料夾中。您只會冒著版本控制和雲端同步（Google Drive、OneDrive、iCloud 等）之間發生衝突的風險。

選擇一個組織識別碼。通常它是依據您的網網域名稱稱反向排列而成。例如，如果您的網域是 `acme.com`，則使用 `com.acme` 作為組織識別碼。此識別碼是您的封包層次結構的入口。本教學使用的組織識別碼是 `io.projectkeep`。

![Directory Structure](../../assets/images/DirectoryStructure.png)

對於 macOS 或 Linux：

```bash
mkdir -p extension-tutorial/src/main/java/io/projectkeep/domino/keep/dbrequests/approvals
mkdir -p extension-tutorial/src/main/resources/config
mkdir -p extension-tutorial/src/main/resources/openapi
mkdir -p extension-tutorial/src/test/java/io/projectkeep/domino/keep/dbrequests/approvals
mkdir -p extension-tutorial/src/test/resources
```

對於 Windows：

```cmd
mkdir "extension-tutorial\src\main\java\io\projectkeep\domino\keep\dbrequests\approvals"
mkdir "extension-tutorial\src\main\resources\config"
mkdir "extension-tutorial\src\main\resources\openapi"
mkdir "extension-tutorial\src\test\java\io\projectkeep\domino\keep\dbrequests\approvals"
mkdir "extension-tutorial\src\test\resources"
```

該結構遵循 Maven 預設值和 Domino REST API 中使用的套件命名。

## 新增 `pom.xml` {: #add-the-pomxml}

在本教學中，僅新增絕對必要的部分。根據您的企業標準，您可能會新增其他項目，列出開發人員、版本控制、檢查樣式、文件建立等。

??? info "pom.xml"

    ```xml
    <?xml version="1.0" encoding="UTF-8"?>
    <project xmlns="http://maven.apache.org/POM/4.0.0"
        xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
        <modelVersion>4.0.0</modelVersion>
        <groupId>io.projectkeep.domino.keep</groupId>
        <artifactId>extension-tutorial</artifactId>
        <version>1.0.0-SNAPSHOT</version>
        <packaging>pom</packaging>
        <name>Keep API Extension Example</name>

        <properties>
        <!-- Adjust Domino & Java version to your environment -->
        <domino.version>14.0.0</domino.version>
        <java.version>17</java.version>
        <keep.version>1.38.0</keep.version> <!-- your Keep version -->
        <maven.compiler.plugin.version>3.13.0</maven.compiler.plugin.version>
        <maven.surefire.plugin.version>3.5.1</maven.surefire.plugin.version>
        <mockito.version>5.15.2</mockito.version>
        <restassured.version>5.5.0</restassured.version>
        <smallrye.jandex.version>3.2.3</smallrye.jandex.version>
        <!-- IMPORTANT: Encoding all UTF-8 -->
        <project.reporting.outputEncoding>UTF-8</project.reporting.outputEncoding>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
        </properties>

        <dependencies>
            <dependency>
                <groupId>com.hcl.domino.keep</groupId>
                <artifactId>keep-core</artifactId>
                <version>${keep.version}</version>
                <scope>provided</scope>
            </dependency>
            <dependency>
                <groupId>com.hcl.domino.keep</groupId>
                <artifactId>keep-extension</artifactId>
                <version>${keep.version}</version>
                <scope>provided</scope>
            </dependency>
        </dependencies>

        <build>
        <plugins>
                    <plugin>
                        <groupId>org.apache.maven.plugins</groupId>
                        <artifactId>maven-compiler-plugin</artifactId>
                        <version>${maven.compiler.plugin.version}</version>
                        <configuration>
                            <source>${java.version}</source>
                            <target>${java.version}</target>
                        </configuration>
                    </plugin>

                    <plugin>
                        <groupId>org.apache.maven.plugins</groupId>
                        <artifactId>maven-surefire-plugin</artifactId>
                        <version>${maven.surefire.plugin.version}</version>
                        <configuration>
                            <testFailureIgnore>false</testFailureIgnore>
                            <includes>
                                <include>**/*Test.java</include>
                                <include>**/*Tests.java</include>
                            </includes>
                            <forkNode
                                implementation="org.apache.maven.plugin.surefire.extensions.SurefireForkNodeFactory" />
                        </configuration>
                    </plugin>

                    <plugin>
                        <groupId>org.apache.maven.plugins</groupId>
                        <artifactId>maven-surefire-report-plugin</artifactId>
                        <version>${maven.surefire.plugin.version}</version>
                    </plugin>

                    <plugin>
                        <groupId>org.jetbrains.dokka</groupId>
                        <artifactId>dokka-maven-plugin</artifactId>
                        <version>2.0.0</version>
                        <executions>
                            <execution>
                                <id>site-gen</id>
                                <phase>pre-site</phase>
                                <goals>
                                    <goal>javadocJar</goal>
                                </goals>
                            </execution>
                            <execution>
                                <id>package</id>
                                <phase>prepare-package</phase>
                                <goals>
                                    <goal>javadocJar</goal>
                                </goals>
                            </execution>
                        </executions>
                    </plugin>

                    <plugin>
                        <groupId>org.cyclonedx</groupId>
                        <artifactId>cyclonedx-maven-plugin</artifactId>
                        <version>2.9.0</version>
                    </plugin>

                    <plugin>
                        <groupId>io.smallrye</groupId>
                        <artifactId>jandex-maven-plugin</artifactId>
                        <version>${smallrye.jandex.version}</version>
                        <executions>
                            <execution>
                                <id>make-index</id>
                                <goals>
                                    <goal>jandex</goal>
                                </goals>
                            </execution>
                        </executions>
                    </plugin>
            </plugins>
        </build>
    </project>
    ```

## 設定版本控制 {: #configure-version-control}

在專案的根目錄中建立檔案 `.gitignore`。從這個[檔案](https://github.com/github/gitignore/blob/main/Maven.gitignore)或這個[檔案](https://github.com/HCL-TECH-SOFTWARE/domino-jnx/blob/develop/.gitignore)中取得靈感。也**強烈**建議建立檔案 [`.gitattributes`](https://github.com/HCL-TECH-SOFTWARE/domino-jnx/blob/develop/.gitattributes)。建立後，初始化並填充儲存庫：

```bash
git init
git add --all
git commit -m 'initial creation'
```

透過頻繁地提交到您的本機 Git，您可以確保在發生任何問題或錯誤時可以恢復。

## 下一步 {: #next-step}

前往[OpenAPI 規範](openapi.md)。
