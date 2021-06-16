# Welcome to Fullstack batch 5

## Softwares to be installed for practicing the concepts and implementing use case

***
Please note : Either you can 
1. Raise iRequest to get these softwares installed on your LTI machine,
2. Use your personal laptop,
3. Use online free version of IDE and tools as detailed in section [Dev Environments Built for the Cloud](#CloudDevEnv),
4. Use your own cloud account(AWS/Azure/GCP/Oracle etc.) to get software installed on Virtual machine.
***


1. [Technical Spec – Solution Development Environment](#TechSpec)
> 1.1. [Front End layer](#FrontEndLayer)
 
>| 1.2. [Java](#JavaMiddle) | 1.3. [.NET](#NET) |
>| --- | --- |
>|1.2.1. [Middle Tier Layer](#JavaMiddleLayer) | 1.3.1. [Middle Tier Layer](#NETMiddleLayer) |
>|1.2.2. [Database &amp; Integration Layer](#JavaDB) | 1.3.2. [Database &amp; Integration Layer](#NETDB) |
>|1.2.3. [Ancillary Layer](#JavaAnc)|1.3.3. [Ancillary Layer](#NETAnc)|
>|1.2.4. [Security](#JavaSec)|1.3.4. [Security](#NETSec)|
>|1.2.5. [Deployment &amp; Infrastructure](#JavaDeploy)|1.3.5. [Deployment &amp; Infrastructure](#NETDeploy)|
>|1.2.6. [Editors](#JavaEditor)|1.3.6. [Editors](#NETEditor)|

2. [Version control](#VersionControl)

> 2.1. [GitHub](#VersionControlGit)

> 2.2. [Activities](#VersionControlActivities)

3. [Dev Environments Built for the Cloud](#CloudDevEnv)

> 3.1. [StackBlitz](#CloudDevEnvStack)

> 3.2. [GitPod](#CloudDevEnvGitPod)

***

# 1. Technical Spec – Solution Development Environment <a name="TechSpec"></a>

_The technologies included in Full Stack are not limited to following but may consist of:_

## 1.1. Front End Layer <a name="FrontEndLayer"></a>

| _Framework(s)/SDK/Libraries_ | _Version_ |
| --- | --- |
| _Angular_ | _8_ |
| _TypeScript compatible with Angular 8_ | _3.4_ |
| _Bootstrap_ | _4_ |
| _CSS_ | _3_ |
| _HTML_ | _5_ |
| _JavaScript_ | ECMAScript 2019 / June 2019 |
| _JQuery_ | _3.5.1 / (May 4, 2020)_ |

***

## 1.2. Java <a name="JavaMiddle"></a>
#### _1.2.1. Middle Tier Layer_ <a name="JavaMiddleLayer"></a>

| _Technology_ | _Framework(s)/SDK/Libraries_ | _Version_ |
| --- | --- | --- |
| _Java Stack_ | _Spring Boot_ | _2 or above_ |
| _Spring MVC_ | |_4.3.x_ |
| _JDK_ | |_1.8.0\_211_ |
| _Maven_ | |_3.6.3 or above_ |

#### _1.2.2. Database &amp; Integration Layer_<a name="JavaDB"></a>

| _Technology_ | _Framework(s)/SDK/Libraries_ | _ **Version** _ |
| --- | --- | --- |
| _Java Stack_ | _Hibernate_ | _Hibernate 4.1.9 Final and 3.3.2.GA or above_ |
| _Jersey JAX-RS / Spring Restful_ || _2.x_ |
| _MySQL_ | |_8 CE (Community Edition)_ |
| _MongoDB_ | _MongoDB_ | _3.4_ |

#### _1.2.3. Ancillary Layer_<a name="JavaAnc"></a>

| _Technology_ | _Framework(s)/SDK/Libraries_ | _Version_ |
| --- | --- | --- |
| _Source Code Management Tool_ | _GIT_ | _2.25.1 or above_ |
| _Build Tool/JAVA Stack_ | _Maven_ | _3.6.3 or above_ |
| _Testing Tool/JAVA Stack_ | _JUnit/Mockito_ | _4.x.x_ |
| _Testing Tool/JAVA Stack_ | _Spring Test_ | _4.x.x_ |
| _Controllers can be tested using Postman Tool_ |

#### _1.2.4. Security_ <a name="JavaSec"></a>

| _Name_ | _Version_ |
| --- | --- |
| _Spring Boot Security_ | _5.x_ |
| _JWT_ |
 

#### _1.2.5. Deployment &amp; Infrastructure_<a name="JavaDeploy"></a>

| _Technology_ | _Framework(s)/SDK/Libraries_ | _Version_ |
| --- | --- | --- |
| _Docker_ | _-_ |
 |
| _Apache Tomcat_ | _-_ | _8.5.4.3_ |
| _Jenkins(CI/CD)_ | _-_ | _2.204.5 and above_ _2.54 is Preferred_ |
| _Node_ | _-_ | _10.16.0_ |

#### _1.2.6. Editors_<a name="JavaEditor"></a>

| _Name_ | _Version_ |
| --- | --- |
| _STS(Spring Tool Suite)_ | _4.6.0_ |
| _Visual Studio Code_ | _1.4.2_ |
| _Eclipse Jee_ | _4.11.0_ |


***

## 1.3. .NET <a name="NET"></a>
#### _1.3.1. Middle Tier Layer_<a name="NETMiddleLayer"></a>

| _Technology_ | _Framework(s)/SDK/Libraries_ | _Version_ |
| --- | --- | --- |
| _NET Stack_ | _ASP.NET Core_ | _2.0 or above_ |
| _.NET Core_ || _3.0_ |

#### _1.3.2. Database &amp; Integration Layer_<a name="NETDB"></a>

| _Technology_ | _Framework(s)/SDK/Libraries_ | _ **Version** _ |
| --- | --- | --- |
| _NET Stack_ | _Entity Framework_ | _EF 6.X_ |
| _MS-SQL Server_ | |_2020_ |
| _MongoDB_ | _MongoDB_ | _3.4_ |

#### _1.3.3. Ancillary Layer_<a name="NETAnc"></a>

| _Technology_ | _Framework(s)/SDK/Libraries_ | _Version_ |
| --- | --- | --- |
| _Source Code Management Tool_ | _GIT_ | _2.25.1 or above_ |
| _Build Tool/.NET Stack_ | _MS Build_ | _16_ |
| _Testing Tool/NET Stack_ | _NUnit/XUnit_ | _3_ |
| _Controllers can be tested using Postman Tool_ |

#### _1.3.4. Security_<a name="NETSec"></a>

| _Name_ | _Version_ |
| --- | --- |
| _ASP.NET Core Security_ | _2.x_ |
| _JWT_ |
 

#### _1.3.5. Deployment &amp; Infrastructure_<a name="NETDeploy"></a>

| _Technology_ | _Framework(s)/SDK/Libraries_ | _Version_ |
| --- | --- | --- |
| _Docker_ | _-_ | _-_ |
| _Apache Tomcat_ | _-_ | _8.5.4.3_ |
| _Jenkins(CI/CD)_ | _-_ | _2.204.5 and above_ _2.54 is Preferred_ |
| _Node_ | _-_ | _10.16.0_ |

#### _1.3.6. Editors_<a name="NETEditor"></a>

| _Name_ | _Version_ |
| --- | --- |
| _Visual Studio Professional_ | _2019_ |
| _Visual Studio Code_ | _1.4.2_ |

***

## 2. Version control <a name="VersionControl"></a>
#### 2.1. [GitHub](https://github.com/)<a name="VersionControlGit"></a>
Git is a distributed version-control system for tracking changes in any set of files.

#### 2.2. Activities <a name="VersionControlActivities"></a>
1. Register on GitHub with your LTI email id
2. Keep GitHub id ready for sharing with your mentor.


***
## 3. Dev Environments Built for the Cloud <a name="CloudDevEnv"></a>

#### 3.1. [StackBlitz](https://stackblitz.com/) <a name="CloudDevEnvStack"></a>

StackBlitz is free cloud hosted IDE for frontend development using JavaScript and Wed development.
Workspace for following technologies and framework creation is supported.

![](https://res.cloudinary.com/practicaldev/image/fetch/s--6tfgkaeB--/c_imagga_scale,f_auto,fl_progressive,h_420,q_auto,w_1000/https://dev-to-uploads.s3.amazonaws.com/i/lkgon3cys84s2ed12hns.png)

Refer [Stackblitz platform](https://developer.stackblitz.com/docs/platform/)


#### 3.2. [GitPod](https://gitpod.io/)<a name="CloudDevEnvGitPod"></a> 

Gitpod is an open source platform for automated and ready-to-code development environments that blends into your existing workflow.

For an overview of Gitpod you should first read [Introduction to GitPod](https://www.gitpod.io/docs/).


Gitpod supports HTML/CSS, JavaScript, Java, .NET etc programming languages and frameworks. 
For full details on the list of languages supported by GitPod refer following link

https://www.gitpod.io/docs/languages-and-frameworks/#languages--frameworks

***


