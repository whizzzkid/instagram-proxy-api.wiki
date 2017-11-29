The proxy supports the following request types.

| Data Type | End Point | Parameters | Sample URL |
|-|-|-|-|
| User Information | /\<username\>/ | \_\_a=1 (advanced enabled) | https://igpi.ga/whizzzkid/?__a=1 |
| User Posts | \<username\>/media/ | callback: \<jsonp\><br>count: \<number_of_posts\><br>cursor: \<next\> | https://igpi.ga/whizzzkid/media?count=3 |
| User Posts<br>(Faster) | /graphql/query/ | callback: \<jsonp\><br>count: \<number_of_posts\><br>cursor: \<next\><br>*user\_id: <user\_id>| https://igpi.ga/graphql/query/?user_id=1606740656&count=3  |
| HashTags | /explore/tags/\<hashtag\>/media/ | callback: \<jsonp\><br>count: \<number_of_posts\><br>cursor: <next> | https://igpi.ga/explore/tags/yyc/media?count=3 |
| HashTags<br>(Convienient) | /graphql/query/ | callback: \<jsonp\><br>count: \<post_count\><br>cursor: \<next\><br>*tag: \<hashtag\>| https://igpi.ga/graphql/query/?tag=yyc&count=3|
|||*: Required||