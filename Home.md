Welcome to the JSFDemo wiki!

## Introduction:

  A simple Hello World Project based on http://javaonlineguide.net/2015/06/jsf-2-2-hello-world-tutorial-with-example-basic-concepts.html. Fixed a few configuration issues related to project facets version.

## Requirements:
  * Java 8
  * Maven 3.5.2
  * Eclipse Oxygen Release 4.7.0.
  * Apache Tomcat V7.0

## Steps:

    1. Configure Maven Window ->Preferences maven 3.5.2, set user settings to /conf/settings.xml 
    2. In Oxygen create a maven webapp  1.1 project
    3. update pom.xml by copying the dependency above junit.
    4. create a java folder under src/main and create a package com.javaonline.jsf and bean under it,    import SessionScoped .
    5. create ResultBean, helloworld.xhtml, result.xhtml
    6. fix Dynamic Web Module version problem (not be able to change version from 2.3 to 2.5 or 3.0). 
        6.1 Go to your project and find ".settings" directory this one
        6.2 Open file xml named: org.eclipse.wst.common.project.facet.core.xml
        6.3 <?xml version="1.0" encoding="UTF-8"?>
              <faceted-project>
                <fixed facet="wst.jsdt.web"/>
                <installed facet="java" version="1.5"/>
                <installed facet="jst.web" version="2.3"/>
                <installed facet="wst.jsdt.web" version="1.0"/>
              </faceted-project>   Change jst.web version to 3.0,java version to 1.7 or 1.8 (your Eclipse version)
        6.4 Change your web.xml file under WEB-INF directory by copying from example , please refer to this article: 
             https://www.mkyong.com/web-development/the-web-xml-deployment-descriptor-examples/
        6.5 Go to pom.xml file and paste these lines:
            <build>
                <finalName>JSFDemo</finalName>
                <plugins>
                    <plugin>
                        <groupId>org.apache.maven.plugins</groupId>
                        <artifactId>maven-compiler-plugin</artifactId>
                        <version>3.3</version>
                        <configuration>
                            <source>1.8</source> 
                            <target>1.8</target> 
                        </configuration>
                    </plugin>
                </plugins>
            </build>
    7. Maven->update project 
    8. Run As-> Maven Clean
    9. Run As-> Maven install
    10. Run As-> Run on Server
 
## Project Structure:
  ![](https://user-images.githubusercontent.com/29063915/32628347-8a305984-c563-11e7-9972-74a9658c714d.png)
  