# NXCLOUD SDK Overview

## Introduction

Welcome to NXcloud-SDK. This document introduces its features and return values.

## Using the SDK

- The NXcloud-SDK project is open source on GitHub. [Download it](https://github.com/nxtele/nxcloud-java-sdk) to get started.
- The JAR package is available from Maven Central. View the [SDK dependency](https://s01.oss.sonatype.org/content/groups/public/com/nxcloud/sdk/1.0.0/) and add it to your project configuration:

  ```xml
  <dependency>
    <groupId>com.nxcloud</groupId>
    <artifactId>sdk</artifactId>
    <version>1.0.0</version>
  </dependency>
  ```

- `AppKey` and `SecretKey` are the credentials used to access the NXcloud API. You can find them in the NXcloud console.

## Modules

- [Email module](https://github.com/nxtele/http-api-document-en/wiki/functional--mail)
- [SMS module](https://github.com/nxtele/http-api-document-en/wiki/functional--sms)
- [Voice module](https://github.com/nxtele/http-api-document-en/wiki/functional--voice)
