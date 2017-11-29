This question applies to other methods as well, so this can be a generic answer.

* So let's say you're browsing a user's post: [https://igpi.ga/whizzzkid/media/?count=3](https://jsfiddle.net/2rcxz51x/2/)

* You now have the post shortcode which you can use to get post info: [https://igpi.ga/p/BbswoeABkT8/?__a=1](https://jsfiddle.net/2rcxz51x/1/)

* This should actually provide you with the location id which can be used like: [https://igpi.ga/explore/locations/414326164/?__a=1](https://jsfiddle.net/2rcxz51x/3/)

This is exactly how IG Api works. You'll need to make 3 calls to the proxy to get the post's location info. However building this feature into the api is not a priority as of now.
