# &nbsp;

## **Intro guide**

Kickass project uses OAuth2 library for serving requests.


You get access only to the data related to the authorized application. For unauthorized request(without access token or with wrong token) you get 401 status code response.

Each store should have separate application.

**TODO**: Add detailed description with exact api urls and examples.

By default all requests return JSON. Other presentation formats such as XML can be added in future.

## **Resources**

### **Deal**

Deal is an entity describing open position for good(s) that are available for sale. Deal has such properties: buyers, start date, duration etc


**TODO: **define possible deal fields


**_Create new deal_**

POST /api/v1/deal

response: Status ok and deal id or status error and error text

**_Read deals_**

GET /api/v1/deals

response: List of elements, each element of list has deal. List can be filtered using multiple modifiers e.g

GET /api/v1/deals?start_before=2014-02-12


**TODO:** define all the modifiers


**_Read deal_**

GET /api/v1/deals/&lt;deal-id&gt;

response: Deal with all fields or 404