# Part 2: Implement Azure Functions (2 Modules)

## Outline 
### Module 1: Explore
* Intro
* Discover
* Hosting options
* Scale Azure Functions
* Module assessment
* Summary
### Module 2: Develop
* Intro
* Development
* Create triggers and bindings
* Connect functions to azure services
* Exercise
* Module assessment
* Summary

# Module 1
Azure function is a serverless artifact 

Azure function vs Logic App

| Factor            | Azure function          | Logic App                  | 
|-------------------|-------------------------|----------------------------|
| Development       | Code first              | Design first               |
| Connectivity      | Bindings                | Connectors                 |
| Action            | Activity                | Ready-made actions         |
| Monitoring        | Application Insights    | Portal                     |
| Management        | Rest api, Visual Studio | Portal, Powershell         |
| Execution context | Locally, Azure          | Azure, locally and on-prem |  

Azure function vs WebJobs

| Factor                      | Azure function                     | WebJobs | 
|-----------------------------|------------------------------------|---------|
| App model                   | Yes                                | No      |
| Testing in browser          | Yes                                | No      |
| Pay-per-use                 | Yes                                | No      |
| Integration with Logic Apps | Yes                                | No      |
| Trigger events              | Both have, but functions have more | -       |

## Hosting options

### Consumption
  * Default plan
  * pay per execution
  
### Flex consumption
  * Pay-as-you-go-billing
  * Virtual network
  * Compute choices
  * Pre-provisioned instances (to reduce cold starts)
### Premium
  * Continuously running
  * More resources
  * Longer execution time
  * Multiple function apps on the same price plan
  * Event-driven scaling
### Dedicated
  * Fully predictable billing
  * Manual scaling
  * App Service Environment
### Container apps
  * Package custom libraries with your function

**Execution time and price plan**  

| Price plan       | Default | Max       | 
|------------------|---------|-----------|
| Consumption      | 5       | 10        |
| Flex consumption | 30      | Unbounded |
| Premium          | 30      | Unbounded |
| Dedicated        | 30      | Unbounded |
| Container apps   | 30      | Unbounded |


## Scaling
| Price plan       | Scale out                        | Max instances                 | 
|------------------|----------------------------------|-------------------------------|
| Consumption      | Event driven, Scales automatically | 100 (Linux)<br/>200 (Windows) |
| Flex consumption | Per-function scaling             | Total memory usage            |
| Premium          | Event driven, Scales automatically                                 | 100<br/>20-100                |
| Dedicated        | Manual/autoscale                 | 10-30<br/>100                 |
| Container apps   | 30                               | 10-300                        |
 
## Module assessment
First attempt: Total failure

## Summary

# Module 2

## Intro
## Development
Function app provides execution context for one or several functions. All functions have the same pricing plan.

Apart from the actual code, there are two settings files that store config for Azure and local execution.

## Create triggers and bindings
A trigger defines how a function is invoked. There are different types of triggers:

* REST
* Storage-based
* Specialized admin triggers

Binding
MORE HERE

Local testing of triggers:<br>
Storage-based: https://learn.microsoft.com/en-us/azure/storage/common/storage-use-azurite?tabs=visual-studio%2Cblob-storage
<br>
Special administrator endpoints to trigger non-HTTP triggers:
https://learn.microsoft.com/en-us/azure/azure-functions/functions-manually-run-non-http?tabs=azure-portal

## Connect functions to azure services
Azure functions need most likely to be connected to other services running on Azure.
Properties
Identity-based (permission needs to be granted)
MORE HERE
## Exercise
## Module assessment

## Summary


