# Domino REST API 逐步引導

## 概覽 {: #overview}

本逐步引導將帶領您一步步使用和配置 Domino REST API，使用工具包括：

- 命令列 (Command line)
- Postman
- Domino REST API **Admin UI**
- 程式碼範例

## 目標 {: #objective}

- 了解如何透過不同的介面使用 Domino REST API。
- 學習 Domino REST API 的配置。
- 透過程式碼練習獲得實作經驗。

## 開始之前 {: #before-you-begin}

在開始之前，請確保您符合列出的先決條件和技能要求。

### 先決條件 {: #prerequisites}

請確保您已完成以下設置：

- 一個已安裝 Domino REST API 且正在運行的 Domino 伺服器。這可以是：
    - 在您的本地機器上
    - 在遠端伺服器上（必須擁有 OS 存取權限）
    - 在虛擬機內
    - 在運行 Domino REST API 容器映像的 Docker 容器內
- 已安裝 Postman 用於 API 測試。
- 已安裝 curl 用於命令列 API 呼叫。
- 已安裝 IDE，例如 Eclipse 或 Visual Studio Code，用於程式碼練習。
- Node.js (LTS 版本) 用於 JavaScript 練習。
- Java Development Kit (JDK 8 或更高版本) 用於 Java 練習。
- 穩定的網際網路連線。
- (可選) 如果有興趣進一步探索，可安裝 Domino Designer。

!!! danger "重要"

    **請勿** 使用生產環境伺服器進行此逐步引導，因為將會進行配置更改。建議使用臨時的本地伺服器。

### 所需技能 {: #skills-required}

- 對 Domino 有基本了解。
- 熟悉容器 (Containers)（可選）。
- 基本 API 概念。
- 能夠使用命令列，最好是使用 curl。
- 對於程式碼練習，需具備 Java 程式設計、JavaScript 和 Node.js 的知識。

## 下一步 {: #next-step}

前往 [Lab 0 - 概覽](lab-00.md)。

<!--
This workshop is designed for a duration of 3.5 h (210 min) and covers the use and configuration of the Domino REST API using:

- Command line
- POSTMAN (or your favorite REST client)
- Domino REST Admin UI
- Code examples

## Agenda

See the menu on the left for the sequence.

## Prerequisites

- A running Domino server with the Domino REST API installed on one of the following:
    - on your local machine
    - a remote server (note: you need OS access there)
    - in a virtual machine
    - in a (Docker) container using the Domino REST API Container image

- [Postman](https://www.postman.com) installed

- [CURL](https://curl.se) installed
- An IDE, like Eclipse or Visual Studio Code, installed

- [NodeJS](https://nodejs.org/en/) (LTS Version) if you want to complete the JavaScript exercises

- [JDK](https://jdk.java.net) (>= 8) if you want to complete the Java exercises
- Internet connection
- Optional (but you want out of curiosity): Domino Designer installed

!!!danger "Don't use a production server"
    We will mess with settings, so you don't want to work on a production system. A temporary local server will do.

### Skills

- Understanding of Domino
- Understanding of Containers (optional)
- Understanding what an API is
- Ability to use the command line (preferably with `curl`)
- For the code exercises:
    - experience in Java programming
    - experience with JavaScript and NodeJS

## Conduct

- ask questions
- try things out
- talk to your fellow participants (a.k.a. pair-programming)-->
