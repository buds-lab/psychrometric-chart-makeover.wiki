The easy way which PJ didn't do because I really want that elusive green padlock on the website
https://colintoh.com/blog/map-custom-domain-to-elastic-beanstalk-application


The hard way but I am trying to get the padlock

https://medium.com/@jbesw/tutorial-adding-https-to-a-custom-domain-on-elastic-beanstalk-29a5617b8842



So far I have

1) Successfully got the SSL certificates
2) Made the route53 hosted zone, and created two record sets. One for `www.comfortch.art` and `comfortch.art`
3) Copied the name servers across to hover

And the website serves http 😄 

Now for the padlock

4) I go to configurations - load balancer, and added an application load balancer to https, port 443, and linked our ssl certificate from step 1