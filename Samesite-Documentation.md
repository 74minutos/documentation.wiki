This is an introduction to the new implementation of **samesite cookies that Chrome is working on and it will be avalaible on July 14th**. Here we have the process updates so far: https://www.chromium.org/updates/same-site

The biggest issue with this process is that the third-party cookies won't be allowed anymore unless we specify the correct method of collection. Here we can find all the information needed to understand the samesite cookies (and cookies in general): https://web.dev/samesite-cookies-explained/

The three major points we have to understand in order to be capable of implement the new configuration are the following:

* _First party cookies vs third party cookies_: Cookies that match the domain of the current site, i.e. what's displayed in the browser's address bar, are referred to as first-party cookies. Similarly, cookies from **domains other than the current site are referred to as third-party cookies**.
* _What is the Samesite Attribute_: this attribute allows you to declare if your cookie should be restricted to a first-party or same-site context. There are 3 different ways to control the behaviour of the cookie: Strict, Lax or None.
  * _Strict_: your cookie will only be sent in a first-party context.When the user is on your site, then the cookie will be sent with the request as expected. However when following a link into your site, say from another site or via an email from a friend, on that initial request the cookie will not be sent.
  * _Lax_: this allows to collect cookies from another first party cookies (a referral site, ie) but neither allows you to collect data from third-party cookies.
  * _None_: you specifically communicate that you intentionally want the cookie sent in a third-party context. This is the only possible option to collect data from ads, social media and that kind of pixels.

![](https://webdev.imgix.net/samesite-cookies-explained/samesite-none-lax-strict.png)

***
**Hubspot Case**

In order to understand a little bit more what we have to do, I'm going to expose the Hubspot case. This is useful because of two reasons: is our biggest tool in a daily basis and it has the two principal issues that we will encounter: 

1. _Hubspot Cookies_: right now, Hubspot is applying the Lax configuration to their own cookies: https://community.hubspot.com/t5/APIs-Integrations/Hubspot-Tracking-Code/td-p/295627 This means that Hubspot tracking code is going to be working as same as always, and we will be able to collect the same information about the users as we used to. BUT, this is only true for all the information referring to Hubspot environment, and we cannot do nothing more about this (Hubspot is the one who has to make this configuration change)
2. _Non-Hubspot Cookies_: This means that all the third party configurations won't be collected (ads, social media, etc) unless we use the Hubspot tool for that purpose: https://knowledge.hubspot.com/reports/what-cookies-does-hubspot-set-in-a-visitor-s-browser (Ads tracking chapter)



