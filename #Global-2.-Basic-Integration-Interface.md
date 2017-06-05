### AuthList(optional) : place one or multiple keys as authentication for polling ads. Among the arguments, apiKey and placement are required.
* arg 1: apikey 
* arg 2: placement 
* arg 3: description(optional), descibe the usage of this key
* arg 4: priority (optional), the key with strongest priority poll the ad first (the smaller number the stronger)

```JAVA 
        AuthList mAuthList = new AuthListBuilder()
            .add("apikey", "placement", "description", 1) //higher priority
            .add("apikey2", "placement2", "description", 2) //lower priority
            .build();
```
### KeywordList(optional） : store one or multiple keywords as the hint for Ad Server when polling ads (poll the ads related to the assigned keyword)
* arg 1: keyword (not case-sensitive)
```JAVA
        KeywordList mKeywordList = new KeywordListBuilder()
            .add("3c")
            .add("cosmetic")
            .build();
```
### AdProfile : Encapsulate all the settings, including AuthList, KeywordList, and Test mode
* setAuthList: assign AuthList
* setKeywordList (optional): assign Keyword List
* setTestMode: set test mode on/off

```JAVA
        AdProfile mAdProfile = new AdProfile.AdProfileBuilder()
            .setAuthList(mAuthList)
            .setKeywordList(mKeywordList)
            .setTestMode(true).build();
```
### Caution
When ```setTestMode```  is on, the SDK will only pull the test ad, whish will brings no benefit to you. Therefore, please turn test mode off once you have finish testing.