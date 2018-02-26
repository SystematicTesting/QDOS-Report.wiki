# Welcome to the QDOS-Report wiki!

## Introduction
QDOS-Report is an Web Application, which is tightly coupled with QDOS Test Automation Framework and responsible for hosting and maintaining Test Reports and Test Suite Catalogs.

## How to setup ?
In order to build the instance of this web application, follow the below steps:
1. Setup the Maven Path and Java Home Path.
2. Build the application using command:
`mvn clean install -P home`
3. Run the application server in local environment
`mvn jetty:run-war`