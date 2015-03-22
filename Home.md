# ReFiManager - documentation

**Note: This documentation is work in progress please be patient**

Javascript file manager wokrs as RESTfull client

## Why new file manager?

I know that there are already a lot of good file managers, but **all** that I saw did not suit me because its server side implementation was predefined and its modification was too hard and was not clean (I often had to make ugly hacks) and it is not good way!

The second problem was that none of the tested file managers did not allow server side implementation as REST

## Concept

ReFiManager is **only** client side implementation. Server side implementation is only under your control and you must create custom or you can use existing implementation if any exist. (some basic server-side implementations will be over time added)

### Benefits

* You have full control over server-side
* Authorization process is depend only on you *(this was be major problem in tested managers)*
* All actions are provided by REST and server-side can be on different server *(next big problem in testes managers)*

### Disadvantages

* More works, you can create server-side
* You have to know what it's REST

## Content

* [[Installation]]
* [[Configuration]]
* [[API]]
* [[Examples]]
* [[Development]]