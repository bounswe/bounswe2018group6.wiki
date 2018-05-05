We've created a little application to have acquaintance with API's. In this case, Twitter was our target and we made several tiny apps to demonstrate our work.
Server can be reached from:


[**http://206.189.12.235/**](http://206.189.12.235/)
___


## Trends by Location (by [Abdurrahman Dilmaç](https://github.com/bounswe/bounswe2018group6/wiki/Abdurrahman-Dilmaç))
#### Description
- Gathers trends information by place. Use WOEID (Where On Earth ID)

#### Input: 
- **woeid**: Woeid numbers for places can be found [in this list](http://www.woeidlookup.com/).

#### Output:
- Trends for given place.


**Web interface:** `http://206.189.12.235/trends-by-place/woeid`

**Example Web interface call:** http://206.189.12.235/trends-by-place/1

**API call:** `http://206.189.12.235/api/trends-by-place/woeid`

**Example API call:** http://206.189.12.235/api/trends-by-place/1

___

## Find Users (by [Ömer Kırbıyık](https://github.com/bounswe/bounswe2018group6/wiki/Ömer-Kırbıyık))
#### Description
- Based on your search query it founds most relevant 5 accounts for that search. 
- Then it fetches very last tweet of that 5 accounts.
- Displays them together.

#### Input: 
- **search-name**: A search query to find users relevant to it. For instance, 'mark'.

#### Output:
- 5 tweets which consist of last tweet of 5 accounts.


**Web interface:** `http://206.189.12.235/find_users/search-name`

**Example Web interface:** http://206.189.12.235/find_users/uskudarli

**API call:** `http://206.189.12.235/api/find_users/search-name`

**Example API call:** http://206.189.12.235/api/find_users/uskudarli


