Zava Wordpress session - Meeting Recording
[Date Redacted]
1h 37m 48s

[Speaker A] started transcription

[Speaker A]   0:03
So maybe you can just share your screen and just maybe I can. It's not an area I'm very good on, but maybe I can just poke around and have a look there.

[Speaker B]   0:12
OK, did you? So I guess you haven't managed to sync in with [Speaker C]. What's his name? [Speaker C].

[Speaker A]   0:19
I I I did, I I did speak to [Speaker C]. So what what he told me that you know he helped a little bit with the one with the one website. He said he wasn't too involved with the other two websites.

[Speaker B]   0:26
Hmm.

[Speaker A]   0:31
You know, he he, he, he seemed to indicate that he didn't set up front door at all, right? You know, like I I saw some front door there that I wasn't sure whether it's so. So front door is 3 purposes, right? So one acts as a global redirect, right? So if you, for example, have.

[Speaker B]   0:36
OK, OK.
Mhm.

[Speaker A]   0:50
A website in, let's say in Europe, in one in South Africa, it will try and redirect you to the closest location, right? Or if a particular website is down, it will just redirect you to the appropriate one. You guys don't really need that, right? Because we're only here in South Africa, but the other two purposes is that it acts as.

[Speaker B]   0:57
Yes, yes.
OK, yeah, mm.
Hmm.

[Speaker A]   1:09
WAF you know for a web application firewall and App Gateway does something similar. Then the third thing that it does is that it provides a CDN capability. It provides a caching capability.

[Speaker B]   1:12
Mhm.
Yes, yes, yes, yes, yeah.

[Speaker A]   1:25
So now normally I think when you try and use our built in service as an optional service there to try and use front door as a cache, right? So when I spoke to [Speaker C], he seemed to indicate that he didn't set that up, right? But it seems like maybe to set up for the other two websites that I.
Are not working. So I just wanted to kind of quickly poke around. It's not an area I know very well, but let's have a quick look. So let's go to just type in app gateway there on top and let's see what we can write on top.

[Speaker B]   2:00
Oh, OK.
We don't have it. Oh, it was app services that we had yesterday.

[Speaker A]   2:05
Yeah.
Yeah, so that one application gateways, yeah.
OK, so there, there, there. So there's the Zava MK8way, right? OK, it's sitting in your prod website, right? So again, this is something that I sometimes like to keep in what I would call a shared resource group because often an MK8way gets used across multiple websites. So let's just click on that.

[Speaker B]   2:23
Yeah.
Yeah.

[Speaker A]   2:35
I did invite him to this session if he could make it right. OK, so yeah, so you can see this is set up. It's got if you look at the tier there, it says we have V2 and it's got availability zone 123, which is also kind of a good thing. So it indicates that it's.

[Speaker B]   2:38
It's a busy man that way.
OK.

[Speaker A]   2:55
Availability Zone supports. Yeah, and you got the tick. So let's go to the settings on the left hand side. It's not an area, no, no, no under App Gateway. Yeah, just click that. OK, so let's go and look at those.

[Speaker B]   2:56
And and got that chick.

[Speaker A]   3:10
Yeah, let's go and let's just figure out where we should start. Let's look at the back end pools because that will indicate to me, you know, what is being set up through Appgateway.

[Speaker B]   3:18
Not on the configuration yet. Is that something else? OK, it's easy. OK, that's fine. That's easy. Oh, sorry, you're still there. OK.

[Speaker A]   3:20
Yeah, I'm in the configuration. Yeah, that, yeah, that one is we have capacity. OK, Yeah. Yeah. So that we don't. Yeah. So let's go and look at the back end pools.
OK, so there's only one day, right? So the the this, yeah, just click on that.

[Speaker B]   3:36
One to one.

[Speaker A]   3:44
OK. And you can see that it's it's linked to just the one app service.

[Speaker B]   3:48
Oh, just the one app servers, which is the main one. OK mm mm.

[Speaker A]   3:51
Yes, correct. All right. So what this indicates and obviously it's a little bit unclear as to whether the other two webs websites have got a a web associated with them, right. You know, so that so that was one of the first things I wanted to check, right. OK, so it so, so I mean the good news is.

[Speaker B]   4:06
Hmm.

[Speaker A]   4:11
They either where if you are going through this, let's just go back. Let's just go back here. Let's hit the back button. Yeah, so we should. I just want to also then see now where is the custom domain specified here?

[Speaker B]   4:17
Let's see if it.

[Speaker A]   4:27
Let's go to private. Let's go to private, sorry, front end IP configurations.
Public configured. Yeah, click that.

[Speaker B]   4:36
That's the public.
It's the IP.

[Speaker A]   4:43
OK, let's go to. I see there's two listeners. Let's go to that second listener. Zava HTTPS listener, yeah.
OK, so there's a certificate. I would assume that that is the certificate for, yeah, for your Zava website, right? So yeah, you're specifying, yeah, because it normally, let me just have a look here quickly.

[Speaker B]   5:00
It's so sad.
Yeah.

[Speaker A]   5:11
I can show it to you to just go, go, go, go. Yeah, just go to just open up a new tab and just type in DNS checker. Just open up a totally new tab.

[Speaker B]   5:12
Oh, yes, there. Yeah, yeah, yeah.
Oh, total new. Oh, come on, that thing. It's killing me again. OK, what must I check?

[Speaker A]   5:22
Yeah.
And just type in, just type in DNS checker.
Yeah, just go. Yeah, yeah, you can click there. Yeah, and that first link should be fine. OK, yeah, you don't need to show another. It's fine. OK, and then just type in.
Your your, your website. Yeah, Zava dot. What's it?
Yeah, I don't know if it's an A name, but let's just check. Yeah, OK.

[Speaker B]   5:54
Are you many in terms of what is it?

[Speaker A]   5:55
OK, that's something interesting.

[Speaker B]   5:58
What are you seeing? Are you seeing something?

[Speaker A]   6:00
No, no. I'm seeing all your IP addresses there, [IP Redacted] and one there down on the right. You can see there's all the IP addresses, right?

[Speaker B]   6:03
Where are you seeing them?
Are you sure this is my IP addresses?

[Speaker A]   6:10
Well, the IP address concerns me a little bit, right? Put in triple W dot Zava dot. Let me just check that.

[Speaker B]   6:12
Uh, yes, yeah, 24 Why?

[Speaker A]   6:25
Uh, you see, here's a here's another. So let me just show you something so that this is another bit, maybe a little minor concern as well, right? So so go go back to your your Azure thing, right?

[Speaker B]   6:26
This is better, yeah.
Yeah, mm.

[Speaker A]   6:39
Yeah, go there. And yeah, we can just go back to, we can just go back on the back page. You can discard those changes. That's fine. All right. You see that IP address [IP Redacted], that that is probably the same. We can go and double check. Let's just see 21. Yeah, let's go and check there.

[Speaker B]   6:51
For the two.
Edit to No, it's not.

[Speaker A]   6:59
It's not.

[Speaker B]   7:00
Yep.

[Speaker A]   7:01
Let us go back again. So what is [IP Redacted] dot?

[Speaker B]   7:02
It's not. It's not.

[Speaker A]   7:07
So the the, the, the this is the website. So what is [IP Redacted]? Let us go back to your.

[Speaker B]   7:12
Now wait with it. What's the difference between what we're doing and the DNS lookup?

[Speaker A]   7:16
It's about the same. It's more. Well, this is showing you the DNS entries that are they're currently specified, right? So when somebody visits www.zava.example.com.

[Speaker B]   7:27
But OK, let me go here and see if it will be the same. Sorry, this one.

[Speaker A]   7:31
Yeah, you can do that, yeah.
It it, there might be no issue here, but I think it's worth a little bit more, yeah.

[Speaker B]   7:43
Are saying to say, yeah, we might not have an issue, but when you check on the other one, you see it's still coming up with a different IP address. Why?

[Speaker A]   7:52
[IP Redacted] Just go. OK, so let me just check. Yeah, this is something I'll have to which other one? Yeah, yeah, I expect it to be the same. Yeah. So let let's go to your app gateway. Just show me your app gateway [IP Redacted].

[Speaker B]   7:55
This. This is the same as the other one. This is the same. Yeah, this is the same as as the.
No, no, no, it's not. It's not the same as the app gateway, but it's the same as the other one that we're picking up on the other side there.

[Speaker A]   8:06
Yeah, but yeah, just. Yes, correct. Yeah. But let let let us go back. So there's another thing you have seen. Go back to your DNS lookup because maybe the C name is correct, right. So you'll see further down there is a C name, right. So you'll see there that the C name is pointing to.

[Speaker B]   8:13
Hmm.

[Speaker A]   8:23
But interestingly enough, yeah, it's it's it's pointing to the CNAME is pointing to your azurewebsites.net one.

[Speaker B]   8:23
The azoo. Yeah. Zava North, yeah.

[Speaker A]   8:35
Which is not generally what we want, right? We want it to point to your to your app, to your app gateway. Well, if it's an IP, then it would be the it would be the A record, but the CNAME record is pointing to. Yeah, I would need to speak to my networking colleagues a little bit more about whether this is a concern or not, right?

[Speaker B]   8:39
IP.
Oh, OK.
Mm.

[Speaker A]   8:54
Because the point is when you hit that website.

[Speaker B]   8:57
Mm.

[Speaker A]   8:58
The senior may not be an issue actually, right? Yeah, we dealt with this with another customer. It might actually not be an issue, but just go back to your app gateway. I just want to double check something. Let's just go to the homepage of the app gateway. Let's just go back.
Yeah, it's fine. Click the top one there. Then there's the on top. Yeah, the first entry. Yeah, yeah. And then it's fine. OK, same, same thing. Yeah, yeah, same thing. Yeah. Want to see what this IP address this shows [IP Redacted].

[Speaker B]   9:13
Hello.
Oh, you want us to go? Oh, this one. OK, OK, yeah.
Yeah, which is the same one that we saw. So somehow then that's a that's a gateway somehow then because we're not getting this.

[Speaker A]   9:28
OK then. OK, OK, cool.
Yeah, go, go to your, go, go to your app services. Let's go to app services.

[Speaker B]   9:41
You see now our app services, I have to go from here.

[Speaker A]   9:43
Yeah, the first one there. Yeah, OK, this one. Let's go to Zava, the top one.
Yeah, good. No, no, it don't have an IP, but actually it will have an IP. If you look a little bit further down, you'll see an IP.

[Speaker B]   9:52
Doesn't have an IP.
Are there?

[Speaker A]   10:02
Is it as an IP [IP Redacted]?

[Speaker B]   10:03
Hey, this looks this looks close to what we're getting here.
Yeah, this is the one.

[Speaker A]   10:14
That is semi concerning to me.
Because that is potentially indicating that your app gateway is not being used, that you are directly hitting your your website and you're not going through your app gateway. I'm going to speak to a colleague just to confirm this and maybe have a separate call with them.

[Speaker B]   10:27
Yeah.
Yeah.
No, no, no. Yeah, definitely we're not using the gateway. Oh, wait, wait, this is. So we've got virtual. This is the virtual IP.

[Speaker A]   10:35
But.
No, the top one. You've got to look at the top one. The first one is the right one, right? So normally what this indicates is that you are going straight to your app service and you're not going through your app gateway, right? That is what this is almost there. And if you click there on the search bar on the left, if you.

[Speaker B]   10:45
Hmm.

[Speaker A]   10:59
Type in custom domain, type in custom domain.

[Speaker B]   11:03
Well, yeah.

[Speaker A]   11:03
Yeah.

[Speaker B]   11:08
There we go.

[Speaker A]   11:09
Yeah, just click on that one custom domains. So I think you probably have two customers. They show 2 custom domains, right? And there's the same IP address, all right. So you'll see you have linked up zava.example.com domain and the zava.example.com domain.

[Speaker B]   11:24
Through this.

[Speaker A]   11:24
Directly into this app service. But from what I can see, for starters, I'm not so sure, but we've got to double check this. I'm going to speak to some colleagues about this as to whether you have got both of these. Well, there's two issues.
A whether both of these are set up on App Gateway and B whether your DNS entries are pointing to App Gateway.

[Speaker B]   11:49
Hey, hang on a second, what is that app gateway?
So this this is the front and public I of the A gateway O we're supposed to be using this.

[Speaker A]   12:07
Correct.
Correct. That's my understanding. But as I said, I'll double check with my colleague, yeah.

[Speaker B]   12:11
Yeah, so. So that means we got it. So that means we got it wrong somehow.

[Speaker A]   12:17
Yeah, so the DNS. So what happens is when you set up a custom domain on App Service, which is what you need to do to get a static IP address, right? Although in this case with Appgateway, you don't always need to do it right. Appgateway can already perform the magic for you, but for other customers who don't use Appgateway.

[Speaker B]   12:24
Yeah.
Yeah.
Yeah.

[Speaker A]   12:36
Gateway or Front Door, they use another service. They always ask us like I've got this right now with another government customer where [Organization Redacted] manages their DNS records, right? And they're not using Appgateway or Front Door, so they want a.

[Speaker B]   12:46
Yeah, yeah.

[Speaker A]   12:52
A static IP right now. Front Door, for example, doesn't give you a static IP, right? In order for App Service to give you a static IP, you need to do that binding that I just showed you, right? But what happens is that here's [Speaker C] here. Hello [Speaker C].

[Speaker B]   13:08
Oh, he's here. Where I know you. Good man. Good man.

[Speaker C]   13:08
Afternoon, guys.

[Speaker A]   13:09
Yeah, well, I'm going to put you straight on the spot. I just was having a quick look at this and I was we were going to move on to other areas. From what I'm looking at here, it looks like App Gateway is set up, but the DNS records are not set up so that it's pointing to App Gateway. It looks like it's pointing.
Directly to App Service.

[Speaker C]   13:32
Yeah, that's that's not right. It should be pointing to to the update way.

[Speaker A]   13:37
Yeah, so so you'll see here. For example, this is the app gateway address [IP Redacted]42. [Speaker B], can you go? Yeah, yeah, go to the DNS lookup, right?

[Speaker C]   13:43
Thank you, give me love.
Did we not? Did we not log the the tickets for [Organization Redacted] to or your your domain guys to update this? I think we did send the e-mail. You even see [Name Redacted] on it.

[Speaker B]   13:57
Were we not updating this? Didn't we put this one?

[Speaker C]   13:58
Hello.

[Speaker A]   14:02
Yes, we.

[Speaker C]   14:02
No, but yeah, OK, yeah.

[Speaker B]   14:05
Yeah, I don't know.

[Speaker A]   14:06
Yeah. So I just wanted to confirm if you know anything more about it. As I told [Speaker B], I think I'd need to speak to somebody with more knowledge about App Gateway and whatever else just to confirm my findings. But right now it does look like, yeah, yeah, yeah. And it also looks like that on the App Gateway, I don't know whether we've set it up for both.

[Speaker C]   14:16
Yeah, no, it should point to the App Gateway. Yeah, it should point to the App Gateway.

[Speaker A]   14:25
WW as well As for the naked domain, right? Where the both of them are set up on the app gateway, it looks like it's only potentially set up to to the one, so the naked domain is not necessarily set up.
Yeah, in fact, in fact, go go back to DNS look up there for me, go back to DNS look up.

[Speaker B]   14:41
Oh.
We even have a firewall machine and on the gateway in front of the gateway, so we're supposed to be coming in the.

[Speaker A]   14:49
Yeah, but yeah, yeah, go back to the DNS lookup and OK and go back to, yeah, just go scroll up. Yeah, go back to, yeah, just go back to home and and then yeah, put in, put in the Zava without the triple W Remember those are two technically.

[Speaker B]   14:55
Oh, the the the the other one.

[Speaker A]   15:05
Different addresses, right? And when I look at these IP addresses, there's something very different here, so I'm even more confused.

[Speaker B]   15:05
Different things.

[Speaker A]   15:15
Just type a look. Let's see if there's a CNAME record for this. So change the A to A or an alias record, then go up.

[Speaker B]   15:23
Come to see in South Africa. We don't even have a South African. Oh yeah, there it is. Yeah, it's still the same. OK.

[Speaker A]   15:26
No, there is the South Africa. Yeah, it should be all the same records. It should. It should propagate all to the same worldwide. It should propagate to the same thing.

[Speaker C]   15:33
No, what? Which? Which IP address is that? Is that the gateway address?

[Speaker A]   15:36
I've that's not the gateway address. I don't even know what those.

[Speaker B]   15:36
Nope, it's not. It's got nothing to do with any of our I addresses.

[Speaker A]   15:41
Change it to the A to AC name.
And then maybe there's an alias. I don't know if there's an alias. OK, so there's no C name, which I didn't expect. Normally the bare record doesn't AF one. See if there's some kind of alias record.

[Speaker B]   15:56
Uh, in terms of which one?

[Speaker A]   15:58
Uh, no, there's no alias records. OK, let's do the DNS look up for Joanna's water that's here at today.

[Speaker B]   16:06
And there's no DNS here, so I must go here now.

[Speaker A]   16:07
No, no, no. Yeah, yeah, there. Yeah, yeah, correct. Yeah. And let's just try. Yeah, leave, leave out the triple W because this is the naked domain. Yeah, to do that.

[Speaker B]   16:23
It come back. Oh yeah. Oh, it's coming. That's just.

[Speaker A]   16:26
This is going through Cloudflare.

[Speaker B]   16:30
Oh, OK, OK, this is Cloud Flay. That makes sense.

[Speaker A]   16:32
Yeah, but I but then, yeah, yeah. So OK, this, this needs to be reviewed properly, right? In terms of, yeah, this doesn't look.

[Speaker B]   16:39
That makes sense.
OK.

[Speaker C]   16:47
Wait a minute, what does that? What does that mean? Because the A record is yet pointing to the the the the gateway, but there's another one.

[Speaker A]   16:49
That's not good. That's.
This is not. Oh yeah, so you've got, you've got two entries and both of them are cloud play, right? But if you if if if [Speaker B] changes that on top to triple W, the triple W record is pointing straight to app service. This one the.

[Speaker C]   17:09
Is there is there a triple W domain? Did you check on that?

[Speaker A]   17:12
There is, yeah, go up, go up. There is WWW. So that's why I said there's a few different issues here. So let's see triple. Let's put WW there on top. No, there is a WW W W is in a better state, right?

[Speaker C]   17:19
I don't think there was a.
Oh, there is a triple though, yeah.

[Speaker A]   17:28
Um 'cause I think triple W has been set up or I think has been set up. I'm not sure. So you can see that one that [IP Redacted] address is the is the app service address.

[Speaker C]   17:37
It's going to the to the app server. Yes, yes, yes.

[Speaker A]   17:40
All right. And there's a CNAME record that's also set up. So chances are what happens is as part of that validation process, something happened. Or maybe, yeah, you know, yeah, I don't know, but it's something right now we're just reviewing this stuff, right? So we can make a list of all of these items.

[Speaker C]   17:42
Yeah, yeah.

[Speaker A]   17:57
Um.

[Speaker C]   17:57
Yeah, but but I just need to confirm, [Speaker B], we did. We wouldn't have set up the gateway if we didn't ask the guys to point the records to it. Did we not do that?

[Speaker B]   18:07
So I think what could have happened here, because the guys that we're working with, they had control over Cloudflare, right? And they prefer Cloudflare from their side. So I think what what what we could have done is we.
Configure Cloudflare to point to the A gateway.
We.

[Speaker C]   18:31
OK, for the, for the, for the, for the the Zava one, not the WWW one. OK.

[Speaker B]   18:33
Yeah, for the Zava. Yes, yes, yes. I think we might have changed Cloudflare. So what we're supposed to have done then was to when we changed the naked one, we're supposed to have pointed it to there. So somehow I think we we got these things a bit.

[Speaker C]   18:48
Updated the other one as well.

[Speaker B]   18:53
Obviously we're too busy then and then we're not sure who's who when we're doing the cut over. So maybe this is a good time to try and and you know, clarify where do we want to, how do we want to get to this website? Yeah.

[Speaker C]   18:56
So.

[Speaker A]   19:00
Yeah, so, yeah.
Yeah. So you see if Cloudflare is set up in a similar to to App Gateway or Front Door, they would have a concept of a back end pool as well and that back end pool could then potentially be pointing either to App Gateway or to App Services, you know and in that case.
It would indicate that even people are coming through Zava, they are going through Cloudflare, right? So in that case you are potentially, I don't know whether you're using Cloudflare as a WAF, but potentially you are then using Cloudflare as a as a WAF, right. So we do have customers who.

[Speaker B]   19:37
Yeah, yeah, it is. It is a, it is a web in terms of, uh, what do you call it? Um, yeah.

[Speaker A]   19:39
Yeah, yeah, yeah. But but but you'd have to check with your with your team who manages Cloudflare records as to whether they are, whether their back end pool is pointing to App Gateway or whether it is pointing to the App Service one, right? If it's pointing to App Gateway, you technically mean.
You have two FS, right? It means you've got the Cloudflare web and F gateway web, right? But your triple W of Zava, that's.

[Speaker B]   20:06
But why are they not the same? Yeah, that's strange.

[Speaker A]   20:08
Yeah, your Zava is pointing directly to app service, right?

[Speaker B]   20:10
Yeah, it's pointing, yeah.
Oh, that's a strange one. And most people will come through the triple, the triple W anyway, so meaning this is what we are using most of the time.

[Speaker A]   20:22
Yeah.

[Speaker B]   20:23
Your OK.

[Speaker A]   20:24
Yeah, so, so, so that's, as I said, something we, you know, we should just note and review, you know, is through. OK, so let's just go through one or two other security things in the same prod website.

[Speaker B]   20:35
Oh, OK.

[Speaker A]   20:41
I I think I saw a key vault. Can you just open up that key vault for me? I don't know if it's been used for anything. Maybe the only purpose for it was to use it for the.

[Speaker B]   20:49
No, no, it's for the SSL certificate. Yeah, we're using it for the SSL certificate.

[Speaker A]   20:51
Is that it?
So you you you're not storing it for, you're not using it for any other stuff.

[Speaker B]   20:58
Now [Speaker C] is here. He was. He is the main man, so he can come in.

[Speaker C]   21:01
Yeah, no, we're not using it for anything else. WordPress sets up the configurations in the app settings of the app server, so we just use it for the certificate sporting.

[Speaker A]   21:10
OK. Yeah, I I saw that yesterday, right. So yeah, technically we should try and modify that, right, so that we store all the secrets in Key Vault. And I think the more recent versions of this of this WordPress set up is actually moved towards a managed.
Identities, right? So we don't even need, so we don't even need that, right? OK, so I think, yeah.

[Speaker C]   21:28
Yes.

[Speaker B]   21:33
Wait, wait, before you move on that one. So you're talking about the using the vault for for security. I'm I'm guessing this is for for for for users on on the WordPress, right? Or what are you saying? It's for something else different?

[Speaker A]   21:46
No, no, no, no. So let me show it to you, right. So if you click on your app service, one of your app services, any one of them should be fine. Yeah, in this resource group you'll have a few app services.

[Speaker B]   21:58
But you know, it's not easy to find them here, so I'd rather go back in there.

[Speaker A]   22:02
OK.

[Speaker B]   22:05
And this one.

[Speaker A]   22:06
Yeah, that one, yeah.

[Speaker B]   22:08
OK.

[Speaker A]   22:08
So when you click here and you and you go on the settings and you look at environment variables.
Right. So if you so, so if you look at something like, let's take an obvious one, database password, yeah, right.

[Speaker B]   22:19
Oh, OK, OK, yes. Like a database. Oh, OK, so this is what you're saying.

[Speaker C]   22:25
You know, Oh yeah, you know why? You know why we why we didn't know the identity route here? The vendor didn't have access to the portal, so the vendor had to log in outside of Azure to get to the database for the initial data changes.

[Speaker B]   22:38
All for the migration years, years and changes here.

[Speaker C]   22:41
Yeah, so and talk to and [Speaker B] and didn't want to give him access to the Azure portal, but would manage that data that you can only get to that database through there or you need to use the web portal and it wasn't good enough. He had to do it via Workbench, MySQL Workbench.

[Speaker A]   22:54
Yeah, so when we set this, when you guys set this up, the manager identity support wasn't baked in right to the to the products.

[Speaker C]   23:01
That was available. It's optional. It's an option that you take.

[Speaker A]   23:04
Well, there are ways. I mean, I I tried it yesterday. There are there are ways of being able to get the username and the password and to log in with those details, right? If you're using manager identity, right? I tried this yesterday, right?

[Speaker C]   23:18
You can enable, you can enable both, yeah.

[Speaker A]   23:21
No, you can set up managed identity and you can go and extract this crazy password for it, right?

[Speaker C]   23:27
Yeah, but I mean, who's gonna OK?

[Speaker A]   23:30
Yeah, so I mean, so you have kind of like 2 scenarios. The best scenario is no password, which is managed identity. The other scenario is where we take this password and we store it in Key Vault, right? And the third scenario is what we have here, which is what the product team initially did, which is not generally our best practice, right? But now sometimes they do.

[Speaker C]   23:47
H.

[Speaker A]   23:50
This for the purposes of, as you said, no, not really migration, it's to reduce complexity, right? So initially I think Microsoft to redo this, they would definitely not do it like this, right? Because our policy now is to enforce stricter security.

[Speaker B]   23:53
Migration, yeah.

[Speaker A]   24:09
Even if it makes life a little bit harder for you, right? So what you'd find is if somebody's new to Azure, it's like, oh, like now where's this password and I need to go into Key Vault and do I have access to Key Vault, right? So it complicates your life a little bit in terms of permissioning and going to find things, but it's still a better process, right? Because it means that.

[Speaker C]   24:24
Yeah, yeah.

[Speaker A]   24:29
You know, generally what we would recommend is, yeah, not too many people would have access to these secrets, right. And I think what, yeah, and what would generally probably need to happen for, you know, for for customers like yourselves and those that are doing a bit more advanced workloads is you'll need to take the stuff that we've given you and customize it a little bit.

[Speaker B]   24:35
OK, so that.

[Speaker A]   24:48
Right. You know, so not just use it out-of-the-box, right. So like in your guys case, you know you've got three different WordPress environments, you know, and you set up three different environments with three different Azure communication services and stuff like that. We would need to modify that environment to be able to say.
Let's consolidate this, right. So and that's the case for most things, right. You know we will give through the portal, we will expose a particular experience, but and that is kind of where I was going to go to next right from a secure, you know if we're moving a little bit away from.
Security, right is if tomorrow something happened to this environment, how would you bring it up? What would the process be to get this environment up and running again?

[Speaker B]   25:35
Yeah, that's a, that's a, that's a big question, Mark, yeah.

[Speaker A]   25:36
OK.
So like is there any like Azure DevOps pipelines? Is there a backup and restore procedure for?

[Speaker B]   25:43
Yes, yes, there is no backup procedure, but we can at the moment we can restore the whole VM if if just the VM which is affected, but obviously if we're talking about.

[Speaker A]   25:46
Oh.
What? What VM? What do you mean by VM?

[Speaker B]   25:58
So remember this? Remember this? Yeah, I remember the app service. Yeah, the app service. Yes, yes, the app service. Yeah.

[Speaker C]   25:58
I think we can referring to the app services. There's the backups there and the databases so we can restore those.

[Speaker A]   26:06
I will just OK like has it been tested? So if you go there under search and you type in backup.

[Speaker C]   26:09
Yeah, we've done it before. No, no on the app service. If you go to there's backups there on the left tricky. So app services are are automatically backed up and the MySQL databases so you can restore back to certain point in time.

[Speaker B]   26:11
Yeah, yeah, I test. I tested it. I tested it. It works like a charm.

[Speaker A]   26:13
Yeah.

[Speaker B]   26:18
It works like a charm. I've tested this.
Yeah, yeah, yeah.

[Speaker A]   26:28
OK, so you guys are using this as a mechanism and you and you like try to test it on a like a I mean on a new environment and everything is is good to go.

[Speaker B]   26:32
Yep.

[Speaker C]   26:35
We've run it on this environment. There was changes done that didn't work correctly and then we responded back back then.

[Speaker A]   26:43
How does it work, [Speaker C]? If it's like if you but.

[Speaker C]   26:45
You restore and then you you create a slot. It creates a slot and then you the traffic to that.

[Speaker A]   26:49
But can you only restore to the same app service or can we restore to a different app service? Just click the restore button for me there. We're not actually going to restore, just hit that button there. So to check here, click that.
So, so let me ask you a.

[Speaker C]   27:04
So you can create a new app service there. Can you see?

[Speaker A]   27:07
OK, but let me ask a different question then. Something totally bad happens to this entire web app. Somebody went along and deleted the whole web app.
Are these backups still available somewhere? So let's say you have ADR scenario and a real disaster.

[Speaker B]   27:20
Yep.
Uh, no, no, no, no. That's that's a Microsoft.

[Speaker C]   27:24
Now then Microsoft must tell us the app service all the. So if someone deleted the app service, you're saying.

[Speaker B]   27:30
Yeah.

[Speaker A]   27:30
Well, I don't know, something really bad happened. Yeah, you deleted the app service or you know, the region. There's some, there's some funny issues.

[Speaker C]   27:33
Yeah, no, there's no with with WordPress. Yeah, the WordPress, the vendors are supposed to. Look, the vendors were tasked with migrating the site. I was just providing support. So if they don't have DevOps then.

[Speaker B]   27:33
Yes, yes, yes, yes.

[Speaker A]   27:43
I'm not, I'm not reviewing you. I'm just saying if we if we're having, if we're having a playbook for, you know, for disaster recovery, right, that says, you know what, that if we have to recreate this environment from scratch for whatever reason, right. So something bad happens in South African N, we want to recreate it in in West Europe.

[Speaker C]   27:46
Yeah, it's not the.

[Speaker A]   28:03
Right. Like a a. Is there a manual document that indicates like now [Speaker C]'s moved along, he, you know, he won the lotto. He's not interested in helping you out, right. And you know, yeah, but I mean technically, technically that's already correct, right. Because [Speaker C] has moved on to a new role, right. So.

[Speaker C]   28:12
I wish.

[Speaker B]   28:12
That's a good one.
Mm.
Yeah, mm.

[Speaker A]   28:23
You know, is there like an operational, you know, are there scripts or even at the worst case scenario, you know some manual document that indicates how somebody would go about getting this environment up and running again?

[Speaker B]   28:36
Nope. That's where you come in.

[Speaker A]   28:39
OK, OK, so OK.

[Speaker B]   28:40
That should be one of your deliverables.

[Speaker A]   28:43
Yeah, no, no. Yeah. I mean, my recommendation is that you guys will probably need to get a partner to help you with this, right? What we'll do is make a set of recommendations or advise in the current state and just on that. So currently there's no, there's no bicep templates or scripting to go and recreate this environment from scratch, right? I mean this.

[Speaker B]   28:51
That's fine. That's fine, yeah.

[Speaker A]   29:03
Environment was created manually through the portal. There isn't any kind of automation for this.

[Speaker B]   29:07
No, manually thanks to [Speaker C].

[Speaker A]   29:09
OK. All right. And then related to that, right? I mean, who who manages and looks after this environment on a day-to-day basis? I think you already gave me the answer that there isn't anyone really dedicated to that, right?

[Speaker B]   29:21
Yes.
Yes, that's why I want to have as much automation so that I can see that the the environment is still performing optimally. I think we did look at that in the reporting and monitoring yesterday, yeah, and it was it.

[Speaker A]   29:35
No, we didn't. Yeah, we didn't look too much at that. So, yeah, so yeah, this is something like on that. So today, if something goes wrong, right, like for example, if we take those other two websites, [Speaker C] wasn't involved with the other two websites, SCM and Careers, as I said, those are not.

[Speaker B]   29:39
Yeah, it was not set up. I think that was what we saw, yeah.

[Speaker A]   29:55
Those don't look like they configured it all through Appgateway or whatever else, right? But like right now when you browse them, they give you an error, right? Do you guys get any alerting or anything else like that to notify you there's a problem? No.

[Speaker B]   30:06
Nope, Nope. And that's what I was saying yesterday to say. I need to get logs of if something goes wrong. Did someone log in and do something, you know, at the back end or something like that? So those are some of the things that I'm saying.
I need to be able to to have some logs so that like like now you are saying that website is not working now is the logs that can tell me good OK this is what happened on on the system that's why it's in the state where it is. We don't have that at the moment.

[Speaker A]   30:41
OK, and then let me just double check something again. Let's go to settings. I think I did look at this yesterday, but I just want to double check it. Yeah, I'm just, let's look at configuration again.

[Speaker B]   30:50
Settings. Now we go.

[Speaker A]   30:57
But there's some settings that look like they took away. It looks like I don't know. I no longer see the 64 bit setting there. They only used to be a setting but 32 bit, 64 bit. OK, so that's yeah. So so I think as I said that SCM basic or the HTTP, FTP one, we probably have to turn off, right?

[Speaker B]   31:05
Oh, yes, yeah.
It.
Make yourself available Monday, please.

[Speaker A]   31:17
What? Um.

[Speaker B]   31:19
Make yourself available for that BSC.
Yeah, they send you an e-mail. Come on, [Name Redacted]. Sorry about that. Yeah.

[Speaker A]   31:28
Yeah, that's fine. Let's go down. So inbound. Yeah. So technically that HTTP version, you know, we we could look at bumping that up to version two, right? It usually gives you a little bit better performance. So this is more performance thing. But again, all of these things need to be tested in a.

[Speaker B]   31:41
Yes, yes, yes, yes. Yeah. Mm.

[Speaker A]   31:47
You know, in a nonproduction environment first, right? So that's a performance thing. Always on is setup. That's fine. Session affinity is is, yeah, that should be fine.

[Speaker B]   31:56
Hey, this is a website, man. We're not selling water, so it's it's fine for now. We can test it. Did it work? Yes or no? That's it.

[Speaker A]   32:03
Yeah, it should. So just on on the performance perspective, right, like do you guys have a view of like how many people visit Zava and has any performance load testing been done?

[Speaker B]   32:19
So, no, so, so, so that is the OK, we haven't done any perform a lot. So, so that is what we're we're getting from Cloudflare, those kind of reports, you know or I don't know if I think it was Cloudflare or Google Analytics.
I don't know where they were getting it from before, so it would be interesting to say now that we are in a zoo, do we have any reporting that we can do? But definitely the guys, the service provider used to give us something from the Google Analytics I think.

[Speaker A]   32:50
Yeah. So I mean, so what what you have in Azure is something called, well, it's part of Azure Monitor, right? And then you have something called Log Analytics as well as something called Application Insights, right? And and Application Insights can provide you some data around.

[Speaker B]   32:55
Hmm.
Yeah.

[Speaker A]   33:06
You know, performance and usage and things like that, right? And then you obviously get the other stuff that you're looking at there on the side, right? The metrics and the logs and everything else now.

[Speaker B]   33:15
Oh, that's good.

[Speaker C]   33:15
Let's just click on Alication Insights there, [Speaker B]. Just want to see if it goes on by default.

[Speaker A]   33:17
Yeah.
No, I see now the challenge that you have is that App Insights didn't really work with PHP, right? I see it says it's enabled, right? We can go and look to see if there's anything there, right? I doubt it, right? OK, so let's click on it. It says your app is connected to your Application Insights resource to Zava.

[Speaker B]   33:39
Wait a second. Oh, yeah, as I click here or on top. Oh.

[Speaker A]   33:40
Water, like in the middle of the page. Yeah, yeah, there is also fine. Yeah, you can. They're the same thing. They'll go to the same place. Yeah. Right. So if we go here, it'll be interesting to see what it shows us. You see, it's showing us almost nothing, right? Yeah. And the reason for, OK, it's only for the last hour. So let's maybe change it to 30 days.

[Speaker B]   33:52
Yeah, this is nothing, you know.

[Speaker C]   33:52
M.

[Speaker A]   34:04
Yeah, you're not getting anything, which I kind of.

[Speaker C]   34:06
Doesn't even give us the server stats that is. I mean sure.

[Speaker A]   34:08
No, no, no. Yeah. Because remember, by default, PHP didn't really have a PHP provider for App Insights, right? So I wasn't expecting to see anything here, right? You needed to do some funny things here in order to be able to. Yeah, you know, but but now with open telemetry, you can. Yeah, I click on users. Let's see.

[Speaker C]   34:22
On the WordPress site.

[Speaker A]   34:28
If there's any client side App Insights, I somehow doubt you're gonna see anything here either, right? But yeah, so this is, I think your colleagues in Zava are busy setting up a website to run on Azure as well and as a partner that's helping them.

[Speaker B]   34:32
And nothing.

[Speaker C]   34:32
Yeah, I don't think so.

[Speaker B]   34:42
The Zava, you mean? Yeah, yeah.

[Speaker A]   34:45
Yeah, [Name Redacted] Zava. So we can find. I'll find out from them as to whether they managed to get some of this open telemetry working right. But if you let us click back now because you you get another different set of metrics, right? Yeah, let us click the back button to see.

[Speaker B]   35:02
Uh, that's another one, yeah.

[Speaker A]   35:02
Click back again. Yeah, so yeah, so there's nothing in App Insights. But as I said, the issue with App Insights is you get even App Insights in the server and App Insights in the client, right? We might be able to get some client information, which is similar to Google Analytics, right? But we would need to instrument the code. Click there on metrics there. Click on metrics, yeah.
So this is this is different sets of metrics, right? So if we for example select with this select metric, go and click that.
Yeah, OK. And we can select for example.

[Speaker B]   35:36
This is more on the Linux box. Oh yeah, we can see what is this HTTP. It's just HTTP more than anything.

[Speaker A]   35:40
Yeah, you can see a bunch of stuff. Yeah. We can look at requests. Let's just look at requests. Let's just take your requests right towards the bottom. Yeah, take requests. An Azure sum of requests. You can see this is for the last 24 hours. These are the sum of requests. Let's just maybe change that aggregation to to Max.

[Speaker B]   35:46
What is which one? Oh, just request.

[Speaker A]   36:00
Something like that.

[Speaker C]   36:03
The sun is busy, [Speaker B].

[Speaker A]   36:03
Yeah.

[Speaker B]   36:04
No, actually, no, actually not. It's busy, but not at the moment. The site is broken now. That's what [Speaker A] was trying to say. But yeah, yeah, yeah, yeah, yeah, yeah.

[Speaker A]   36:05
Yeah. Well, yeah, so, so, yeah, yeah.
Yeah.
Yeah, yeah. So, so, so you can see the Max, you know, like, yeah. So at that particular point, you'll see that at a particular point the most you got to was like 140, right. So if you go there to where the 140 is and you hover over it, you know you got it February 11 yesterday, you had 140 requests coming through around that time.

[Speaker C]   36:14
It's broken.

[Speaker B]   36:28
Oh yeah, yeah.
People wanting to find that where it's water.

[Speaker A]   36:34
Yeah, you know, at at that particular time, right. So obviously you can look at the average request, you know, the other things are.

[Speaker B]   36:37
Yeah, well.
Oh, this is good to see how where where do people visit the site? What time? Yeah.

[Speaker A]   36:44
Yeah, so if you go back, you know other things that we would look at, but you'll see some of those other things are available for you by default on the overview. So if you click on the overview, let's just see if it's there and no, no, just just go up again or just just duplicate this. I'll just leave this one, just right click this table and duplicate it.

[Speaker C]   36:45
But.

[Speaker B]   36:47
But but this is.
What's the overview now?
Uh.

[Speaker A]   37:05
You can just right click on the tab, just right click on the tab and say duplicate.

[Speaker B]   37:07
Where do you do that? Where do you write this?

[Speaker A]   37:10
No, just go up on on the actual tab.

[Speaker B]   37:13
On the tab, yes, yes, yes, yes. Duplicate them.

[Speaker A]   37:14
Yeah, yeah, right click there and just say duplicate here and then just go to overview. So some of these are useful for performance reasons, others are useful from the perspective of do you, are you doing right sizing, right. So if we look here and you click on monitoring there on the right hand side next to.
Properties, it says monitoring. No, no, no. Go to no, no. On the right hand side. No, right hand side. Yeah. Just where you were. Just where you were. Yeah. Yeah. All right. So this shows you the key metrics and it's for the last hour. So, so, so, yeah. So we, yeah. So you can change that right where it says.

[Speaker B]   37:37
Right hand side.
Uh, yeah, OK.
Uh, the data in data out, yeah.

[Speaker A]   37:51
So.

[Speaker B]   37:52
Oh, and that's the the request as well, the response time.

[Speaker A]   37:54
Yeah, there's your request. Yeah, you know data in. So usually what I you don't. According to there's no HTTP server errors in the last hour. Scroll down.
Configuration. OK, this is not giving me some of the stuff that I wanted. I thought it would show it to me. Oh no, that's yeah, let me show you the. So let's go to the App Service plan now, right? So if we click on where can we go to?
Yeah, there it says app Service plan right on the right hand side. On the right hand side, Yeah, right hand side, far right, far right. No, on top a little bit on top and towards the right. Yeah, yeah, click that. So you get a different set of metrics, right? Some for the app service and some for the app service plan, right?

[Speaker B]   38:24
Where you seen that right hand side?
Uh.
Oh yeah, yeah.

[Speaker A]   38:40
So click on Overview. No, it didn't. OK, click on the actual plan name. My apologies. So click there on the plan name. Yeah, there. All right. So here you'll see a different set of metrics. All right. So if we look at this, it tells you that you've got no issues with respect to memory and CPU. All right. In fact, in fact, you probably.

[Speaker B]   38:49
Uh, it's it's also got the matrix.
Oh, yes. OK. Mm.

[Speaker A]   39:00
Means you're over spec, right? Because you can see you've never, you've not really gone past 13%, right? And on the memory side, you're also only at 13%, right? So generally we look for this to determine. So these are the kinds of things where you normally set up alerts, right, that if your CPU percentage is.

[Speaker B]   39:01
Yeah.
OK.

[Speaker A]   39:18
Is is more than 80% for more than a certain amount of time, then there is an indication that you know that you have a potential bottleneck, right? And that's when you start getting errors, right? You guys are way lower that that is maybe even an indicator that you could that you could probably.
Reduce the the size of your of your app service, right?

[Speaker B]   39:37
Nope.
No, it's not. It's not really giving giving me that assurance that I can reduce, but yeah.

[Speaker A]   39:47
Yeah, sometimes what you do get is we do have Azure Advisor and Azure Advisor can sometimes advise users. Let's just scroll up there a little bit so I check something. I think that's all that you need here. So this is for how long. OK, it's not telling me.

[Speaker B]   39:59
No, it's it's a nights. It's hours or something. It's not a lot mm mm.

[Speaker A]   40:02
Yeah. So, so again you can go to monitoring and if you want to get a lot more detail, you know you can go and extract that, right. So, so normally what would happen here and again you see if you look at your, let's look at your diagnostic settings.
Actually, let's see. I think this one. I can't remember what we found yesterday. Yeah, there's no diagnostic settings, right? So over time you lose this data, right? So if you if you want to, if you want to go in, you know, do a bit more analysis, like if you click on logs right now, I don't think you're gonna see anything just above that.

[Speaker B]   40:26
Oh.

[Speaker A]   40:35
Diagnostic settings, it's logs, right? And normally what people would do, you can just close this down. Yeah, close this right. You'll see if you click select a table.
So you've got no tables, right? Because we're not sending the data off here, right? Because normally this is where we could go in, do some additional analysis in terms of, you know, CPU, memory and lots of. So a lot of these metrics would end up coming here and similarly even some of that stuff I showed you yesterday, the logs and whatever else would also come here.

[Speaker B]   40:50
Our tables.
Uh, OK.
Mm mm.
They'll come here. Uh, come.

[Speaker A]   41:09
And then what happens is once the logs are here, you can then set up alerts based upon that, right? So you can see you can set up alerts there as well when it's above metrics there's alerts, so you can go and set up some alerts to notify you if certain things have happened, right? So.

[Speaker B]   41:27
Mm.

[Speaker A]   41:29
You can say send me an e-mail or an SMS if I've got into a certain if the memory of the CPU is a bit high or low, right? OK, so I think what we found yesterday when it came to.
High availability is you guys did have zone redundancy turned on for this main website, but for the other websites that those were not turned on, right? Let us go back there. I just want to see whether there's a health. Let's go back to the main site again.

[Speaker B]   41:53
Yeah.

[Speaker A]   42:01
I just want to see if there's a health check that' set up.
This is a bit semi challenging maybe to do with with with WordPress, right? I think go to configuration.
Actually let us check something. Click on the right hand side which says recommendations. I just want to see whether it does tell you anything about sizing.

[Speaker B]   42:20
What is that recommendation?

[Speaker A]   42:21
Yeah, just this is where you work. Just go down about 5 centimeters.

[Speaker B]   42:25
Oh, yeah, yeah, yeah, yeah, yeah, yeah, yeah, yeah, yeah, yeah. It's been a long day. You need to to let me know what's going on there. Oh, yeah. OK. I think we got a green.

[Speaker A]   42:29
Yeah, just a little bit towards. There we go. Yeah.
Yeah.

[Speaker C]   42:35
The health check is not configured there you could see on the right.

[Speaker A]   42:38
Yeah, you see, yeah, there there's the health check. All right, so here's some of the stuff we spoke about. All right. Now you see, this is a bit interesting because I'm not finding that setting for web application should only be accessible over HTTPS, right? And it's and it's.

[Speaker C]   42:51
It should be under configuration, isn't it there?

[Speaker A]   42:53
Yeah, they've changed a little bit, [Speaker C]. This kind of confuses me, right? Just click on that where it says enable health check for no, not that one, but that one. Yeah, that one's more important. And I found the same thing with another customer today where it was apparently on. Yeah, click on it.

[Speaker B]   43:08
I did not moving. Whereas not moving.

[Speaker A]   43:09
Why nothing is happening? Yeah, so click on configuration again. Let's just see if it's there.
I don't know whether they remove this because also that 64 bit setting I no longer see there.
But I'm sure we checked this yesterday and I'm sure HTTPS on only was turned on, right? We have because we don't want them to access your website just through normal HTTP.

[Speaker B]   43:36
Yeah, why is it taking time today? It will get it that busy.

[Speaker A]   43:38
Just just click instances and come back to configuration. Like just below it, just click instances and come back to configuration, yeah.
Yeah, so you see this is a useful tool just to show you what's actually happening in the background, right? That all three of your instances are running fine, right? But you'll see there it says health check is not configured, right? So sometimes we can point app servers to a particular URL to check to see whether the environment is up and running properly and it can use that as the.

[Speaker B]   43:56
Oh, OK, OK.

[Speaker A]   44:09
Is for determining whether your website is is functional or not. So let us Scroll down again.

[Speaker B]   44:11
All right, here we go.

[Speaker A]   44:17
SSH always on.
Session affinity. Oh, it's off. OK, that one I recommend you turn to on, right? This one shouldn't break anything, right? But that one should definitely be set to on, right?

[Speaker C]   44:22
Oh, it's off. It is, yeah.

[Speaker B]   44:32
But even this one shouldn't break anything unless if your certificate.

[Speaker A]   44:36
Yeah, that one I'm not. Yeah, yeah, that. But that other one, you know, we would generally recommend that you turn that one on.

[Speaker B]   44:44
And this one, nothing. Oh, it's TLS. It's not SSL, OK.

[Speaker A]   44:48
Prevent prevents. I need to check that one. I need to review what that that one looks like a new setting to me. I don't remember seeing that end to end TLS encryption.

[Speaker C]   44:55
Which one is that?
Oh.
Yeah.

[Speaker A]   45:01
I don't remember seeing that in the. Yeah, I don't remember seeing that. I'll need to do some homework on that one. OK, so we looked at a lot of security from a disaster.

[Speaker B]   45:07
OK.

[Speaker C]   45:09
Just save this [Speaker B] at the top. Sorry [Speaker A].

[Speaker A]   45:12
Yeah, this quick saves the end up, yeah.

[Speaker B]   45:13
Which one? Oh, save. Oh, yeah, OK.

[Speaker C]   45:14
The same, yeah.

[Speaker A]   45:17
Yeah, right. So as it for this particular website, from a high availability perspective, you know you do have multiple instances and they are running on an availability zone. So that's very good. Your other two websites look like they're not set up for that, right? So that you don't have the high availability and whatever else set up.
The health checks are not here. There is something else which is a bit more advanced, but I wouldn't recommend that we turn this on. I'll I'll just show it to you. We can look at it even here. You see the diagnose and solve instances and you can stay where you are. Click the undiagnose and solve problems.

[Speaker B]   45:46
OK.

[Speaker A]   45:53
There is something called auto heal, right? But I don't always recommend this one, right? Where is auto heal? Is auto heal here? So this is also a very useful tool, right? You'll see there and availability tells you two critical issues. Yeah, there's auto heal, right? But let's click on availability first.

[Speaker B]   45:59
Where is it? Oh.
All right, this one now.

[Speaker A]   46:12
It is 2 critical view more details.
Yeah, so this is exactly what we just spoke about, right? The health check feature and distributing your web across, right? Autoheal is is an interesting feature where you know if your app crashes it can kind of like auto heal, right? I don't generally use it a lot. For me, it's kind of an optional one. Sometimes it can even be problematic.

[Speaker B]   46:19
Oh yeah, and the and the multiple distances account.

[Speaker A]   46:36
Use as much. I don't. I don't generally use this one too much.

[Speaker C]   46:37
Yeah, no, I've not. I've not used it also, to be honest.

[Speaker A]   46:40
Yeah, so, so, so, so not two issues, right? The other thing, you know, if you want a really, really highly available environment, which I don't think you need in this particular case, is to set up this in multiple regions, right? So you know what you could do initially is to set this up in ZA North and ZA West.
You know, but I don't think you need that. But if you guys undertook any exercise around, you know what they call RPO and RTO recovery point objective and recovery time objective.

[Speaker B]   47:11
No, not, not yet. That's why we are still going. Remember, we've just come into this environment now, so we still have to to to to do those things here.

[Speaker A]   47:17
OK, OK, so no, so no.
OK, so no, so no one's defined like you know that give the website like how much downtime are you prepared to have? How there's no, there's no data entry occurring here, right?

[Speaker B]   47:22
Yeah.
No, no, that's all I was saying that luckily in terms of our website, we're not that it's more of a read only giving people information. They are not putting anything. The only one that we're bidding with is things like carriers and obviously going into the future we're looking into.

[Speaker A]   47:37
Read only, yeah.

[Speaker B]   47:50
Yes.
And tend us whether people can upload automatically and the issue there obviously is whether Microsoft now that we are in Azure, do we have tools where people upload it can drop in into like some sort of a SharePoint where internal people can have access and some.

[Speaker A]   48:08
Yeah.

[Speaker B]   48:11
like that. That's it.

[Speaker A]   48:12
Yes, I mean we normally recommend that you put it into BLOB storage. You know it can get into SharePoint. We've got to look at what the full, you know what that full workflow is about, right. You mean we we can get it to SharePoint. You know one thing though that [Name Redacted] [Speaker C] and I were talking about is another customer where you know you don't want too much complexity either, right. So you know you.

[Speaker B]   48:18
Yeah.
Yeah.

[Speaker A]   48:32
You end up with, hey, we got SharePoint integration with other stuff, but if that's what's required, that is quite possible, right?

[Speaker B]   48:37
No, no, no, no, no, not really. The only thing is what we said, because I remember one of the reason why we came in here when the website was sitting on another hosting site, right. The issue there was if people upload that information is needed by employees.
That are inside your back. What? How do we go and access that information back to us? You see, so as yeah.

[Speaker A]   49:00
Oh, we, yeah, we, we, we can make a mechanism for that. So, so just on that when it comes to careers and it comes to that supplier chain management, those are about they're both WordPress sites. I mean like what they heavily customized WordPress sites.

[Speaker B]   49:04
Yeah.
Yeah, yeah, yeah.
Not really. No, no, no. At the moment they are not heavily. Like I said, at the moment they are more fair read only. We're not able to upload tenders. I know that [Organization Redacted], they are running on a zoo and they are able to do uploads. So it will be interesting. How did they get it right?

[Speaker A]   49:36
You know, we can easily do uploads, right? I mean, that's not really a problem. For example, [Organization Redacted], they've built their own custom tender system where people upload documents, right? Yeah, I think some of those do end up in SharePoint, but as I said, for simplicity's sake.

[Speaker B]   49:46
Yeah, yeah, yeah, yeah. Oh.

[Speaker A]   49:53
We will upload it into Azure BLOB Storage and then once it's in Azure BLOB Storage, you've got full access to it, right? So what happens in a lot of cases like this is you end up having two sites, right? You have a site for the public and then you have a site for your internal administrators, right? The people who are.

[Speaker B]   50:06
Hmm.
Oh, so they can. Yeah, it's the same thing. Like what we do, we've got an administrative path, which is for the internal people. But what you're saying is we can separate it completely.

[Speaker A]   50:10
Uploading, you know, the tender process, yeah.
Yeah.
Yeah.
Yeah, yeah, you can separate it completely. Well, I mean, they'll speaking, they'll be speaking to the same back ends, right? So they'll, you know, they'll have the same documents and whatever else, right? But for example, your administrators will have access, let's say, to all the documents. But me as the public, I might only have access to certain documents, right? So if I.

[Speaker B]   50:26
Yeah.
Yeah.

[Speaker A]   50:40
For example, is part of a tender process. Somebody's asking me to upload my ID. I don't want that to be available to the whole world, but some who's an administrator might need to review that ID, right? So yeah, we can end up putting it into SharePoint. We can end up putting it into BLOB storage.

[Speaker B]   50:45
Yeah.
Yes, yes, yeah.
Yes, yes, yes, yes.
Hmm.

[Speaker A]   50:56
What's the future? I mean, like those two websites, I mean, are they, are they working elsewhere? Is the problem that they're just not working in Azure? Like who's looking after those two websites? Like, am I getting into a?

[Speaker B]   51:05
So the issue, no, not really. It's actually a good one. That's what I was asking you. So, So what happened here when we saw the website was being hosted on an independent environment completely and that's why we asked for for this to say, OK, let it come back.
to us so that this data we know it's sitting on our environment, which is being taken care by Microsoft for us, right? And we do have that relationship with Microsoft, obviously. So So what happened now is we have a service provider who's looking after the WordPress, right, website in a way.
So I think there was some, that's why I didn't want to go into that. There was some payment issues and I suspect these guys might have gone and changed something for us not to be able to go in at administrators on on the side. That's why I'm curious to say we need to make I need.
To make sure that these things I've got total control because no one can go and log these things so that if someone log I should be able to go and say I when I you are being naughty now I'm locking you away rather than them locking me away and yet I'm the owner of the system you see.

[Speaker A]   52:21
So, so when you go to that other website like let's let's let's go to this website here right and click the on overview and let's try and and if you browse to the admin page, has the admin page even come up?

[Speaker B]   52:25
Yeah.
No, it doesn't. It started from there. I mean, I give you, I give you an, I give you an example yesterday. Even the the, the, the normal website is up, right?

[Speaker A]   52:35
So click there. So click there.
Right.

[Speaker B]   52:45
So what is it? Zava? This is this is the the normal website, right? I should be able to log in as an administrator, but it doesn't bring the administrator window at all. Now I don't know what it's doing now.

[Speaker A]   52:50
Yes, OK.
Yeah.
Is is that the right website? Is is it?

[Speaker B]   53:02
Yeah, it is. It is. I don't know why it's complaining. Maybe it doesn't like that.
Oh, what doesn't like that WPN login? Why?

[Speaker A]   53:13
Yeah, that that's what I'm wondering, whether it's WP login or whether it's something else.

[Speaker B]   53:18
Oh, WP admin, WP admin, WP admin. Yeah, maybe it's that.

[Speaker C]   53:20
WP Edmonds.

[Speaker A]   53:23
Yeah, it's WP dash admin. Yeah, it's WP slash admin.

[Speaker B]   53:25
Let me see if, let me see if this one come through and then I'll show you. Uh, here we go. I'll use the waking one, OK?
So this is if I say WP admin which is this one.

[Speaker C]   53:38
Yeah, there's a redirect issue. That's interesting.

[Speaker B]   53:42
So it was not giving me a redirect last time, it was just it was just taking me back to to the normal website, meaning that someone is putting a redirect to say if someone want to do.

[Speaker A]   53:53
Try, try, try, try putting triple W there. I just want to see what happens with the triple W.

[Speaker B]   54:03
It takes me back to the same it remove it somehow.

[Speaker A]   54:06
And and the other website when you go to SCM Zava. Series WP Edmond.

[Speaker B]   54:09
Oh, this one. You see, yeah, this is what I was saying that I was instead of getting to the admin part, it redirect you to the normal one. So meaning we've been locked from the admin side.

[Speaker C]   54:23
But was this site also managed by the the other vendors at one point? Oh, OK, yeah, I see the WW one does redirect you back. So I assume in the normal one that there's a there's a redirect loop there, but that's why it's causing the.

[Speaker B]   54:24
Yes, yes, yes, yes, yes, yes.
Yeah.
Yeah, so, so, so, So what happened is somehow I suspect they might have gone and did a redirect so that we are not able to do updates to the website until we pay them. That's that's that's that's the downside of giving people more more rights than what they are supposed.

[Speaker C]   54:48
Hmm.

[Speaker B]   54:56
That's what I'm saying. I need to find a way to. Oh yeah, that's the question that I was saying to [Speaker C] to say [Speaker C] is here. You can assist us in terms of can we have these users, the admin users who are on the WordPress coming in through the intra login.
Can we do that?

[Speaker C]   55:15
Yeah, I'm not sure. I meant like SSOSSO on the admin.

[Speaker A]   55:16
What do you mean by in? What do you mean by intra? Oh yeah, I don't know. In fact, that's one of the things I was gonna half mention it. It depends on whether somebody has built some WordPress integration with NSHA and is and there's a good chance that they have done this.

[Speaker B]   55:25
Hmm.
No, even if they have not done it, we must do it. Yeah, we must do it.

[Speaker A]   55:35
Right.

[Speaker C]   55:36
Yeah, I agree.

[Speaker A]   55:38
No, no, no, no. But what I'm saying is that it's usually up to the person. So here we go, all right. WordPress offers a WordPress login with Azure or plugin, right? So this is it comes from Word. So if we go here, all right, wordpress.org, plugin, login with Azure, all right, all in one Microsoft.

[Speaker B]   55:44
Hmm.

[Speaker A]   55:57
SSO login done by their company, [Vendor Redacted], right. And then sometimes what you will find is that if you go into Entra, you will find we need to speak to our security guys here, right. Our security guys will be able to tell you whether there is.

[Speaker B]   55:57
Yeah, this is what we need. Yes. Oh, OK.

[Speaker A]   56:14
I don't know whether I'll have this. I don't know if I'll have it. So but you see, you always gotta be careful when it's from a third party, right? Just to make sure it's, you know, it's properly verified and everything else like that, right? You know, but but sometimes Microsoft has our own ones.

[Speaker B]   56:15
Yeah, there.
No, for sure, yeah.

[Speaker A]   56:30
Right. You know, so yeah, if it comes from a third party, then we just gotta, you know, check what what there is. But but but yeah, in fact, here we go. They they actually, this is our own website.

[Speaker B]   56:35
Yeah, yeah, yeah. It's obviously.
Oh.

[Speaker A]   56:41
And it's recommending this mini orange authentication plugin, right? So this is one of the other elements, right? Is that we also would recommend MFA for your WordPress environment. But yes, you can also then do SSO login, right?

[Speaker B]   56:45
Oh, so it's a lugin. Yeah, yeah.
Because that because that in itself one of the reason why we are having issues now is because we don't have a total control of of who can administrate at the WordPress at the moment. So that's why I'm saying once we can take that and then as much as the service provider will be here, we should be able to monitor.
What is it that they are doing and so forth, you know, going forward?

[Speaker A]   57:17
Yeah, it generally, I mean, it's normally a lot of people who are doing this, right? But yeah, as I said, normally comes from a third party, right. But you can see there's your options there, right? Register your WordPress. But in this case, it's more from from the admin perspective, right? I mean, you could, I mean, some people install WordPress for internal use.
In which case they would implement single sign on for everybody, right? Well, that's if they're using WordPress for internal use, right? So if it's only and then if they do want people to, they have a customized.

[Speaker B]   57:38
Hmm.
Oh, OK mm.
Yes, yes, yes, yeah.

[Speaker A]   57:54
Let's say portal or whatever else, they might want to know who the user is, right? In which case they will need that, right? OK, you can share your screen again. So we've talked a little bit about disaster recovery and as I said, you probably need a bit of an operational handbook.

[Speaker B]   57:58
Yeah.

[Speaker A]   58:10
Um, let's see. So back up and recover. So so the database itself is not being backed up, right? Or is that also being is that backed up?

[Speaker B]   58:16
Now it's it's also being backed up.

[Speaker A]   58:19
OK. And tell me in in in this particular one, let let us go to that resource group.

[Speaker B]   58:20
The database.
Oh, actually the whole. So the whole app service is getting backed up, meaning the database is getting backed up as part of that. So the only thing that we can look at, I think I'm not sure if I played around, I think I did. Let me just double check.

[Speaker A]   58:30
OK, let let.

[Speaker C]   58:38
But the databases by default also get backed up [Speaker B]. So this backup here is just the the way that the content so.

[Speaker B]   58:38
Um.
Yeah, yeah. Oh, so that's it. They said there's a separate database back up. Yeah, I come.

[Speaker A]   58:48
Oh, sometimes it does. Yeah, I think depending on the which database it is, we sometimes back up the database. But yeah, you might you.

[Speaker C]   58:48
Yeah.
You can go check on the let's check on the the the the server or the databases.

[Speaker A]   59:01
Yeah, yeah, yeah. Well, I mean, I'm talking about app service backup. Sometimes we'll back up a database if it's, I think like Azure SQL. So if it's MySQL, I'm not sure whether it does it as though.

[Speaker B]   59:10
Where were we? Where? Where were we seeing those? Was it on the resources? Were we seeing all the?

[Speaker C]   59:16
Just search for just type MySQL in the search box on top.

[Speaker A]   59:23
Oh, there we go. So backup and restore. Oh, there we go. And it is about to change it. But right now it's possible, right? It says it's only changing in 2028 app service custom backups. It might have to be a custom backup, right?

[Speaker B]   59:38
Yeah. Oh, much we have to when he said custom.

[Speaker C]   59:39
M.

[Speaker A]   59:40
So let me see automatic backups.

[Speaker C]   59:41
The second one there, [Speaker B], yeah.

[Speaker B]   59:43
This one.

[Speaker C]   59:48
And then let's just select the one where the prod.

[Speaker B]   59:49
So I think it's thing on this one.

[Speaker C]   59:53
So [Speaker B], you're saying you can't get into the admin for any of your sites now, even the SCM and the careers one?

[Speaker B]   59:58
Yes, yes. So they've locked us out basically.

[Speaker C]   1:00:03
Now you see there's also a server version you need to upgrade to.

[Speaker A]   1:00:05
Yeah, yeah, yeah. So we we picked this up yesterday and unfortunately even the latest version of the WordPress thing, they're still using, they're still using this older version. But I think what you were looking for here was the yeah.

[Speaker C]   1:00:17
Go backups.

[Speaker B]   1:00:19
Pick up. Where will it be?

[Speaker C]   1:00:21
Again, the settings maybe.

[Speaker A]   1:00:21
Uh, normally under settings. Yeah, under settings normally.

[Speaker B]   1:00:25
Oh yes, yeah, settings, backup and restore.

[Speaker C]   1:00:30
Yeah, there we go.

[Speaker B]   1:00:30
Yeah, it's doing the same thing. Yeah, it's doing the same thing back up. So these are specific backup. You can see database backups basically. Yeah. Oh, OK.

[Speaker A]   1:00:31
Yeah, yeah, yeah.
Yeah.
Yeah, but but is it? Again, this is one of those funny things where you know they might take into account scenarios where somebody you know with a database service is all up and you need to back it up. When you get into a really full bed Dr. environment, you know, like let's say where this whole environment is gone, you might have to just fully review as to whether these backup types are still available.
Right, so just while you're here, just click on advisor recommendations.

[Speaker B]   1:00:59
That's fine.
Where is that advisor coming?

[Speaker A]   1:01:05
It is 1 below, just one below.

[Speaker B]   1:01:08
Oh, yeah, OK.

[Speaker A]   1:01:09
Yeah.
OK, we spoke about Defender SQL. We spoke about most of these. And yeah, there you see there's another third option, right? Talking about Geo backup if required, right?

[Speaker B]   1:01:26
Oh, OK. OK. That's the one that you are referring to. And then this one, what is this?

[Speaker A]   1:01:29
Yeah.
That that was the one we're talking about, you know, Azure Active Directory mode, yeah, so so that you could log into your database, you know?

[Speaker B]   1:01:34
Or the Active Directory. Yes, yes, yes, yes, yes, yes, yes. And then this one we we talked about the Defender as well that we don't seem to have Defender. I think even for the app services weren't.

[Speaker A]   1:01:47
That yeah, I think one of the we found that that that that you did have Defender for the app service but not for the database. That's what we found, right? What you also then got to check is whether you've got Defender for Key Vault. I just want to check one other thing. Can you can you go to your storage account? I don't know if anything is being stored in your storage account.

[Speaker B]   1:01:55
Oh, OK, OK, OK, OK.
What is? What is?

[Speaker A]   1:02:08
So if you can go back to to the to the resource group or you can just search for storage accounts, yeah.

[Speaker B]   1:02:16
Storage, storage, storage.

[Speaker A]   1:02:18
No, yes, it will be in the same resource group or otherwise just go back and and just go back and we can look for storage accounts.
OK, that's fine. Yeah. Yeah. So are there any storage accounts here? Let's just get in.

[Speaker B]   1:02:32
Oh yeah, this is the one of many pages I should.

[Speaker A]   1:02:36
Yeah.

[Speaker B]   1:02:37
At the end point, then it would have been easier to search for storage. Here we go.

[Speaker A]   1:02:42
Yeah, so you do have, you got, you got. I don't know which one is linked to which. Yeah, that one. Yeah, that BF one. Yeah, click on that.

[Speaker B]   1:02:46
This is the production database here.

[Speaker A]   1:02:52
OK, OK, so this is read access Geo redundant storage. I I think generally they do make this thing publicly available, but let's just go have a look there under so read access. OK, so that that's good, right? Read access Geo redundant.
Uh, click the on Uh data management on the left hand side.

[Speaker B]   1:03:14
Data manage, man, where is it all down there?

[Speaker A]   1:03:17
Yeah, and just click on.

[Speaker B]   1:03:22
Dependency production.

[Speaker A]   1:03:23
Oh, apologies. No, no apologies. Click on data storage, which is to up. Yeah, and click on containers.
Hey, click down the WPF BLOB.

[Speaker B]   1:03:36
Oh.
What does BLOB stand for?

[Speaker A]   1:03:40
A binary large object. OK, OK, there's actually nothing in here, right? So, so there's nothing.

[Speaker B]   1:03:43
Oh, OK.

[Speaker C]   1:03:46
You're looking for the network, the network access one for public.

[Speaker A]   1:03:49
No, not really. I mean, so I think by default they do set this up to be public, right? Because I think if people are storing pictures and whatever else and those pictures need to be public anyway, right? Yeah, so I don't think they make these things private anyway. I was more just interested to see whether stuff.

[Speaker B]   1:04:01
Accessible, yeah.

[Speaker A]   1:04:08
Is being uploaded here, right? And whether you know their way of what is being.

[Speaker B]   1:04:12
Oh, so this is the BLOB that we can use.

[Speaker A]   1:04:14
Yeah, so technically when you're trying to do uploads, you know we would generally recommend you upload it here, all right. You upload it into this BLOB storage, all right. So well, yeah, so even for a custom solution, but even, you know, even with WordPress, right? You know, if there's options as part of WordPress to upload images and documents and whatever else.

[Speaker B]   1:04:18
Yeah.
Oh, that's what you mean. OK.

[Speaker A]   1:04:34
You can actually set up BLOB storage in WordPress, right? So yeah, this is probably not being set up here, right? So all your images and whatever else ends up going here, right? Yeah, you're asking about backups. You can quickly go back to the App Service. I can just.

[Speaker B]   1:04:39
Oh, OK. OK.

[Speaker A]   1:04:53
Quickly show you that. Uh, let's go back to.

[Speaker C]   1:04:54
And I'm gonna, I'm gonna hop off [Speaker A]. Please, please include me in the next session. If I can make it, I'll I'll join. Yes, [Speaker B].

[Speaker A]   1:04:57
Yeah, I'll get school. I saw. Thank you.

[Speaker B]   1:04:58
Before, before, before.
Before you you open was you guys mentioned that what his name have managed to do this upload of tenders by themselves. Is that was it? Did you guys? Yeah, yeah.

[Speaker A]   1:05:04
OK.

[Speaker C]   1:05:17
Yes.

[Speaker A]   1:05:17
Well, they use a partner to do the development, right? I mean, the reality is today I don't even recommend custom development, right? There's quite a few partners and ISV's out there that.

[Speaker B]   1:05:21
Oh, they use the partner to do the, yeah.
Yeah.

[Speaker A]   1:05:34
That have tender management systems, right? So I think it would be useful to be able to understand the future of this tender management system and careers, right? And what you guys want to do, right? I mean.

[Speaker B]   1:05:37
Yeah.
And careers, yes, yeah.

[Speaker A]   1:05:51
A career website is something that, yeah, these days with with GitHub Copilot and Vibe coding, you could probably get a careers website up and running in no time, right? You know, in terms of the capabilities that you want, right? And it's probably tons of.

[Speaker B]   1:06:02
Oh, OK. Mm yeah, yeah, yeah, yeah. Mm.

[Speaker A]   1:06:08
Yeah, options out there for a career website that WordPress might even just be a little bit of overkill, right? So it's not supply chain management is that one can get a lot more complicated, right? But careers in terms of just again, you need a management system where somebody can upload the careers and another one where you can.
Do it. But honestly, these days with Vibe coding I could probably get something half decent in in in, you know, in in a few hours, right? I mean, you're getting me interested to even try and test it out, but.

[Speaker B]   1:06:37
OK.
That's that's that's OK, that's fine, that's fine. That's why I'd say, I mean, I didn't want to jump, but I just wanted to to just say guys, if you hear anyone talking about how to do these things, whether it's internally or from one of your project, just maybe point point us to the right direction.

[Speaker A]   1:06:42
Yeah.
Yeah.
Yeah.

[Speaker C]   1:06:55
So So what I will add there [Speaker B] the same as what we saw now what [Speaker A] showed us with the the plugin that you can use for.

[Speaker B]   1:07:03
Integration. Yes, yes.

[Speaker C]   1:07:04
So you might find there's a plugin that you can add on your WordPress site that will allow you to expose, upload and download functionality. We just need to see if there's anything on the Microsoft site. Maybe recommend what you can use that that's probably the quickest way if you want to do it on your existing site.

[Speaker B]   1:07:10
To do exactly that. Oh, OK.
Yes, yes, yes. OK.

[Speaker A]   1:07:20
Yeah. And sometimes you've got to ask yourself whether you really want the overhead of WordPress for a pure, you know, what is WordPress giving you, you know, for, you know, for that, right? But I mean, I just did a quick search for tender management software in South Africa and I came up with three or four different URLs, right?

[Speaker C]   1:07:21
But but yeah.
Yeah, that's the thing.
Yeah, yeah.

[Speaker A]   1:07:40
They run on Azure or not, I don't know, right? But we we could probably find some partners who you know who do do that, right? You know, but.

[Speaker B]   1:07:42
Hmm.

[Speaker C]   1:07:47
And then the nice part there, it gets much more simplified, right? If you go, if we get something like that, it's one app service, one database, these admin. It's going to be a simple management system. Users have admin logins, some users have normal logins and that's it. Like it it yeah, this the the WordPress stuff gets very complicated and it it constantly changes to Ahmad's point.

[Speaker A]   1:07:50
Yeah.

[Speaker B]   1:07:51
Yeah.
Yes, yes.

[Speaker A]   1:08:07
Yeah, it's.

[Speaker C]   1:08:08
So it might not be a bad idea to look at it that a standalone app service, yeah.

[Speaker A]   1:08:13
Yeah, you know, it's is it. I mean, careers. Honestly, I think you can get a simple careers website up and running in no time, right?

[Speaker B]   1:08:21
OK, wait, wait, wait, wait, wait, wait, wait, wait. We had this question for [Speaker C] as well yesterday. [Speaker C], remember why we had to end up with three system. We we at the time were not able to to do subdirectories, right?

[Speaker C]   1:08:31
Yes.

[Speaker A]   1:08:32
Yeah, I did speak to [Speaker C] about it. Yeah. Yeah.

[Speaker C]   1:08:36
Yes.

[Speaker B]   1:08:36
Is it something that is doable now? Do you know if there's a development on the Azu side where they allow a subdirectory?

[Speaker C]   1:08:44
I haven't looked at that in a while, but yeah, I I don't think the way the way they did it because it's separate databases with their own set of files. It's it's because it was running on a server VM, right? It's easy to set it up the point different app services with with.

[Speaker B]   1:08:46
OK.
Yeah.
Yeah.

[Speaker C]   1:08:59
Forward slashes, but yeah, in Azure it's a bit different dedicated app service with the files to dedicated database and if you want to do the multi site, it uses the same database but it's a different structure. So with the migration it would be too difficult to kind of.

[Speaker B]   1:09:15
But but to build, but but to build, we should be able to get something like that. The problem was more the migration, right? OK, because I'm just thinking now when you guys are saying get a new system that is not running on WordPress for example, and then my thinking is OK, how do we get it?

[Speaker C]   1:09:16
Put it into this the setup.
Yeah, yeah, yeah.
WordPress, yeah.

[Speaker B]   1:09:35
To look into our existing website, all we do, we just if you click here and then it run these things in the back. That's what I'm thinking about it, right?

[Speaker C]   1:09:41
Oh yeah, yeah. With custom you can definitely, we can definitely do that. But yeah, the just just the time and effort and to how much point we might need a partner to help you with that.

[Speaker B]   1:09:46
Do that, yeah.

[Speaker A]   1:09:49
Yeah, it yeah, it also depends how we go about deploying it and whatever else, right? But sometimes you can play tricks, right? You can say visit this URL, you know, and then we do a redirect to another URL, right? Even today, even today, we could make that happen, right? You know that somebody types in Zava dot 00A slash careers.

[Speaker B]   1:09:54
Yeah.
Yes, yes, yeah.
Hmm.

[Speaker A]   1:10:08
And we just do a redirect, right? Yeah. So it depends on how we deploy it. The issue that [Speaker C] told me that why we couldn't do multi site was because you had three different databases, right? Whereas with multi site we needed, we can do a bit more homework, but if that core things.

[Speaker B]   1:10:09
Yeah. And then they redirect to to a different site. Yeah, yeah, yeah.

[Speaker C]   1:10:21
Databases.

[Speaker B]   1:10:22
Yes, yes, one database.

[Speaker A]   1:10:28
So I mean, WordPress at its core hasn't really changed now for a good while, and it's probably just because so many people use it that you can't make too many big changes anymore, right? It's just highly dependent. So let's quickly go to. I just wanna mention this.

[Speaker B]   1:10:38
Hmm.

[Speaker C]   1:10:39
Um.

[Speaker B]   1:10:43
OK. Can we release? Oh, you want us to release [Speaker C] now? OK. Thank you. Thank you, [Speaker C]. Tasman, thanks for your time. Looking forward for for on our next engagement for you to join us.

[Speaker C]   1:10:43
OK. Cheers, guys. Yeah, I'm. I'm leaving. Yeah. Cheers, guys. Thanks, [Speaker A]. Thanks, [Speaker B].

[Speaker A]   1:10:46
Yeah, we can release one and we we'll be done also in about, we'll be done also in about.

[Speaker C]   1:10:53
Yeah, no, definitely, man.

[Speaker A]   1:10:54
Well, [Speaker C] is [Speaker C]'s a GitHub guy. So you know, I, I, I, I, no, no, no, I no. Well, I I showed [Speaker B] that, you know, even for him, GitHub Copilot can be very useful for him, you know, and for his team, you know, when when you're low on capacity and capability, this, this tool helps you a lot with all kinds of things, you know?

[Speaker C]   1:10:56
Yeah, maybe we can build it. Yeah, yeah, maybe we can talk there.

[Speaker B]   1:10:57
Oh, OK. OK.
Oh, OK.
Mm.

[Speaker C]   1:11:06
Nice. Nice.
Yeah, yeah, definitely.

[Speaker B]   1:11:14
Please, please, please, [Speaker C], you must, you must introduce us to it. It's a it's a powerful one.

[Speaker A]   1:11:14
Yeah.

[Speaker C]   1:11:18
OK. OK. I'll speak to [Name Redacted]. We could look at having a a initial session, show you some of the stuff there. [Speaker A] is also really good at it, so it might be me or him. But yeah, OK. Thanks guys. Cheers. Bye.

[Speaker B]   1:11:27
OK. OK. No, that's fine. Thanks, [Speaker C]. Thanks. Cheers, man. OK.

[Speaker A]   1:11:28
OK.
Yeah, so just I think you're asking. I just wanna have a quick look at it. Let's go to the app service.

[Speaker B]   1:11:39
Which one?

[Speaker A]   1:11:40
Any of them, yeah, yeah. And then let's go to back up again.

[Speaker B]   1:11:42
The same one that we've been working on there.
Oh yeah, you mean the backups? Yeah.

[Speaker A]   1:11:50
Yeah, so you see there it says configure custom backups.

[Speaker B]   1:11:52
Oh, OK.

[Speaker A]   1:11:54
Right. So when you go there, you might be able, but you can see the size is limited, right? So it tells you where and whatever else you want. Click the on it, yeah, and click the on advanced.

[Speaker B]   1:12:02
Uh, maximum size of 10 gig and and so forth.

[Speaker A]   1:12:08
Yeah, you see here backup a link database, right?

[Speaker B]   1:12:10
The thing is being, but the thing is being, oh, backup link, but the thing is being retired in 2028, yeah.

[Speaker A]   1:12:15
Oh, alright.
Yeah, yeah. But it's still in a few years, right? So, but as you can see, it doesn't find a a connection string right now. So we might have to like crook it because the way he did it was a little bit weird. Just let me just check something quickly for you. I I think that we'll end up on this. It's nothing really to do with the review. It is just about seeing whether we can get you back into your.

[Speaker B]   1:12:28
Yeah.

[Speaker A]   1:12:37
Environment. So click you. Let's let's go back to your environment variables there. I just wanna check something.

[Speaker B]   1:12:38
Please, please, please.
If you can do that, that would be good.

[Speaker A]   1:12:45
OK, so let's see. Yeah, so let's Scroll down.
OK, So what is set up PHP my admin set to? What's the value there? OK, so it's set to true. OK and you've got a database name and a database password and a username. So I'm hoping. So let me see when we say set up PHP admin, what is the URL for it?

[Speaker B]   1:12:55
Cool.
Yeah.

[Speaker A]   1:13:10
Just want to check app service. Uh, WordPress. I just want to get the.

[Speaker B]   1:13:15
What is that? I think its PHP my admin or something I can't remember.

[Speaker A]   1:13:18
Yeah, it's called PHPmyadmin. That is correct. Yeah. OK, so OK, so let's try and browse to your. Just give me the URL. Let's try and go through the azurewebsites.net domain. So just.

[Speaker B]   1:13:21
Hmm.
Don't I have it?

[Speaker A]   1:13:35
Right click on overview. Um, OK and then just yeah, click on the default domain.

[Speaker B]   1:13:40
Uh, this one. Yeah, OK.

[Speaker A]   1:13:42
Yeah, click that OK and then just add.
Add PHP my admin after the end of it PHP my admin on word.

[Speaker B]   1:13:46
The PHP.
I think it's there.
It should be actually date this. I've used it. Not this one. Yeah, this one. Yeah, that's the one. Yeah, I've used that before.

[Speaker A]   1:13:55
No, not that one. Not that one. PHP my admin. Oh yeah, that one. Yeah, sorry, that's the right one. Yeah, click that.
So that does come up and what are you allowed to get in here?

[Speaker B]   1:14:07
No, they've changed it so they the the my my my username has been um, unless if I use the ones that are there.

[Speaker A]   1:14:14
OK, so OK, yeah, so let's try the other ones then. So let's go back there and let's go to environment variables and let's see whether you can log in there. So choose the database username there. Yeah, take that.

[Speaker B]   1:14:27
Where do you copy that? What is the copy? It's not here anymore.

[Speaker A]   1:14:30
Just click on database username. Click the on database username. Yeah, click there and then just yeah yeah.

[Speaker B]   1:14:35
Oh, and then you copied from your account. No, that's a copy somewhere.
I date this.

[Speaker A]   1:14:44
Yeah. OK. And then, well, no, I don't know if the password is different. OK, let's. OK, there we go. All right. Yeah. Yeah. So technically, if you go into that first database there, yeah, that first one database, right, you should find a WP under score, I think users.

[Speaker B]   1:14:47
No, it's the same. It doesn't change. Yeah, it doesn't change. Yeah.

[Speaker A]   1:15:01
Um.
A AWP under score uses Uh one.
There's no WP under score users, so where is WPO?

[Speaker B]   1:15:11
Wait, wait, wait, let's see. Maybe. Maybe it's different.
OK, this is this is user. If the the don't know, it doesn't have that specific. Oh, it seems to be busy this thing. Just hang on.

[Speaker A]   1:15:25
Uh, show me. Go back to edit there. I just wanna check something.

[Speaker B]   1:15:29
Add edit.

[Speaker A]   1:15:30
Yeah, I know the the environment variables. I just wanna check something there. Yeah, uh, it says database name.

[Speaker B]   1:15:33
Oh yeah, I'll call you.
Yeah, that's the one.

[Speaker A]   1:15:40
So is that the same name [Resource ID] something?

[Speaker B]   1:15:41
I think so, yeah. That's why it, uh, give us the. Yeah, that's the one.

[Speaker A]   1:15:44
Oh, OK, click, click there where it says one. Is there is there another set of tables there?

[Speaker B]   1:15:48
Sure.
Oh yes, quite a lot.

[Speaker A]   1:15:52
Oh, lots. OK, maybe then just search for it. Search for search for WP under score users.

[Speaker B]   1:15:54
Oh.
WP under score.
So.

[Speaker A]   1:16:01
No, there's no WSP. OK, it's not finding anything. Just do WP under score.

[Speaker B]   1:16:04
Now wait, but let's see it's this is just WP. Most of them. Is it under score? Yeah.

[Speaker A]   1:16:12
That's that's what I remember it being. Um.

[Speaker B]   1:16:14
WP under score it's not giving us. I will show you looking at all those tables.

[Speaker A]   1:16:24
Yeah, it's W it's normally WP under score users. Just type in users there.

[Speaker B]   1:16:28
Wait, let's.
Let me see. I can do this thing. Wait, shall we go to the end?

[Speaker A]   1:16:35
Yeah, go to the end.

[Speaker B]   1:16:37
There's no WP. There's no WP under score WP something something.

[Speaker A]   1:16:37
WP.
Oh, there's. OK, there's the users there. Go to that one. I saw over there one. I just saw it just now. Just type in users there. Let's see whether it does a clever search.

[Speaker B]   1:16:47
You threw one.

[Speaker A]   1:16:55
No, that wasn't the right one. I did see one there. I think it was around page 6 or something. It it it it wasn't WP or something else, but it had users there. Yeah. OK, get rid of that you there. Yeah, get rid of that. I did see it somewhere.

[Speaker B]   1:16:56
And doesn't.
Uh, this is WS chat users. Yeah, it's chat users.

[Speaker A]   1:17:11
No, it wasn't that it it literally said users go to the next page.

[Speaker B]   1:17:11
Not this one.
Oh.
Let me go back to the previous page because I think I was going up.
Yeah.

[Speaker A]   1:17:30
Uh, 5 WP under score. Now go again.
I thought it. I I thought I PQ. I thought it started off with an S So just carry on. Let's go in the other direction. Oh, there is it. OK, so there is the users AWPCAZV users. Click that.

[Speaker B]   1:17:38
Right.
User activity.
Who is seen that?

[Speaker A]   1:17:50
Like 4 up.

[Speaker B]   1:17:54
Oh, this one. The matter. Oh, this one.

[Speaker A]   1:17:55
Yeah, no, no, no, no. The one below it.

[Speaker B]   1:18:02
Yeah, these are the users.

[Speaker A]   1:18:04
OK, so there's your users, right? And yeah, you might be there, right? And usually it also indicates if you're in admin or something like that. So you got number of rows 25, so it might be more than 25. Yeah, so you gotta click next.

[Speaker B]   1:18:06
So I must be here.
Oh.
That's the next.

[Speaker A]   1:18:24
On page one, yeah, it is the next day on top or the yeah, on either page.

[Speaker B]   1:18:28
And I need to clean up this thing. Some of the guys are not here anymore.

[Speaker A]   1:18:34
Yeah, so so these passwords are all.

[Speaker B]   1:18:39
Encrypt it.
Um.
Oh, yes, yes, you did. Yeah, you did. Yeah, you did to say it will put something, yeah.

[Speaker A]   1:18:53
So this gets you into the database. Once you're in the database, you're obviously in dangerous territory, right? You know, so you.

[Speaker B]   1:19:00
Wait, wait, wait. I don't have a search here. Why can't I see? Why can't I see my? Why can't I see myself here?

[Speaker A]   1:19:04
And there's a search stable there on top which says filter rows.

[Speaker B]   1:19:11
Don't see my son.
Go to result.

[Speaker A]   1:19:16
Yeah, I don't know how it's filtering the rows in this particular case.

[Speaker B]   1:19:18
Oh oh, so that's a different thing. Why can't I see my name here? Am I blind?

[Speaker A]   1:19:24
Just click. I don't know how is it sorted. So maybe CPU allowed to click by user login. You're allowed to sort by if you just click on user login, does it sort it?

[Speaker B]   1:19:29
Directory order. That would click. Nah, I don't think so. Oh yeah.

[Speaker A]   1:19:34
No, right. Yeah, right now it's yeah, click that. Let's just see.

[Speaker B]   1:19:37
Yeah, that's better. Let's see where it is.
There I am. So I am blind. So I am blind. So yeah, so wait, wait. So where we are now? This is a good thing. OK, where we are now, right? So we've got two issues. The other issue is the fact that they they are redirecting and the other issues. So actually.

[Speaker A]   1:19:47
There you are, [Speaker B]. Yeah.
Yeah.

[Speaker B]   1:20:06
Maybe the issue here is redirect more than anything else now, but I can't remember this password myself either.

[Speaker A]   1:20:12
Yeah, So what you need to do here you I I I don't want to you know you well, it's not working anyway, right? But you need to click edit there, right? I said. I think the details I sent you in the e-mail. I know I've done this in the past. You need to click edit right? You you then need to give it a a new password, right? But you'll see somewhere along the way.

[Speaker B]   1:20:16
Yeah, mhm.

[Speaker A]   1:20:31
You would need to tell it that it's MD 5, right? So you'll it will convert it for you, right? So I think just check that e-mail that I sent you. Alternatively, you would you would delete the record and recreate it, right? So what you'll see in the table will be the hashed password.

[Speaker B]   1:20:39
Yeah, I remember.

[Speaker A]   1:20:46
Right. And yeah, I don't know whether you could create the password outside and then put the MD 5 password or whether it will where it says Varchar 255, is there a drop down there?
Where it says user pass. What's that drop down? Just go there.

[Speaker B]   1:20:58
Where you send that?
Now it says the number of characters.

[Speaker A]   1:21:04
Let's just see. Now you see there's a bunch of stuff there. Carry on going down, see if there's, see if there's MD 5 or something there. Yeah, you see, there's MD 5. So yeah, you know, so you normally use this to set your own password in the format that you like. And when you say MD 5, it will do some work for you, right? And.

[Speaker B]   1:21:06
Oh yeah, current is in now.
Yeah, there it is. Uh.
And then convert it, yeah.

[Speaker A]   1:21:22
It'll then convert it to MD5 for you, right? I forget the exact steps, but I think there's quite a bit of there's quite a bit of documentation if you just do a normal search around resetting a password in WordPress and if you just right so that will get you in. Why your WP admin is still not working, I'm not sure.

[Speaker B]   1:21:34
Wow. OK, this is good. Hmm.

[Speaker A]   1:21:42
All right, and whether this?

[Speaker B]   1:21:43
There is a redirect somewhere. They probably did a redirect somewhere on the code, I suspect.

[Speaker A]   1:21:49
So let me just see. Well, let me just So what was that? Did you give me the URL? Give me the URL in the chat window. I just wanna see if you.

[Speaker B]   1:21:56
The same one, this one.

[Speaker A]   1:21:58
Yes, yeah, the Zava one, yeah.
Just want to see if we go to that URL whether it makes a difference. I don't think it does.
But you see, the fact that you've got the database right is always a good thing because, but always a dangerous thing, right? So you've got to make sure you've got good backups here.

[Speaker B]   1:22:19
Now obviously you need to, you need, you need to have good backups and you need to know you can't just jump. You need to, especially when you are in the edit format like this.

[Speaker A]   1:22:22
Yeah.
Yeah.
Yeah, yeah, this one is fine because it's your users, right? But like when you've got other stuff to do with your forms and everything else, right?

[Speaker B]   1:22:30
Yeah. Oh, so you want to see whether the redirect is being done from a database or outside the database?

[Speaker A]   1:22:37
Well, well, ultimately everything ends up getting stored in the database, right? Or just about everything should be stored in the database, right? So.

[Speaker B]   1:22:43
Hmm.
Yeah.

[Speaker A]   1:22:49
This one is not even allowing me WP admin. Oh yeah, you're right, it's a straight.

[Speaker B]   1:22:54
Redirect now.

[Speaker A]   1:22:56
OK, this one. The other one is taking too many redirects. This one is just redirecting me straight there.

[Speaker B]   1:23:00
Now it does that most of the time. I was surprised why I'm seeing too many redirect now. Normally it does that without telling you anything, unless if I've done so many. I've tried so many of them.

[Speaker A]   1:23:13
Yeah, I'll, you know, we we probably need a a WordPress expert to help us here. You know, yeah, I'll, I I can check that website broken. We clear cache clear.

[Speaker B]   1:23:20
But go to GitHub and check where where do you put in redirect. Yeah, just check that one quickly.

[Speaker A]   1:23:28
And as he talks about the plugin, you know, yeah, you see the problem is you can't log in, right? Can you just I'll rename the plugins? Yeah, I you see, you see, you see.

[Speaker B]   1:23:37
What? No.
Oh yeah, yeah. Oh, so he's talking about the plugins.

[Speaker A]   1:23:45
Yeah, the only other way you could potentially do this is the trick that you did yesterday, you know, which is to SSH in, right?
Right. And you see, sometimes people do this by design, right? Or WP admin, because you you don't want, you know, you don't want the end users to go to your WP admin website, right?
You know, so sometimes it's not necessarily them being nasty, it just could be a case of, hey, we don't want people to.

[Speaker B]   1:24:14
No, no, no. But all I'm saying is what I'm saying is it used to wake.

[Speaker A]   1:24:19
Oh, all right. You you see sometimes the only other place where it could be right is a WP config PHP file, right? There there could be something like that, right? You know, where we might have to turn on debugging and stuff like that, but.

[Speaker B]   1:24:19
Hmm.
Wait, wait, wait, wait, wait, wait. Get to that thing so that we know what we are talking about.

[Speaker A]   1:24:48
Yeah, you see, that's the other reason why I think they might have. They might have left FTP on, right? We might have to end up FTP ING into this site and clearing.

[Speaker B]   1:24:55
Now we can. I mean, we are in the site anyway.

[Speaker A]   1:24:58
Yeah, well, yeah, I don't know. Sometimes the FTP one is a bit easier to see.

[Speaker B]   1:25:03
No, I prefer this one. It's easier. We'll get there. Don't worry.

[Speaker A]   1:25:11
Uh, you've done this a few times.

[Speaker B]   1:25:13
I've done this a full time and then that's your WP admin, WP content, all those things, your WP logging PHP unless if they've oh that was what WP admin not login.

[Speaker A]   1:25:28
Uh, this one will be WP config I think.

[Speaker B]   1:25:30
Yes.
What is config? Yeah, date is.

[Speaker A]   1:25:35
There's yeah you. Yeah, it's it's not a directory. It's a file. So you'll have to like do a kit or something on it and whatever else. But there's the I can see WP config. Yeah, I can see it there.

[Speaker B]   1:25:38
Hmm.
With a friend.
Sure.
I just want to make sure it is a file WP admin. I know it's a it's a what do you call it?
Come.
The directory.
OK, this is that's your user, whatever your users are seeing here. So this is where all those things are. I guess menu PHP, but where you saying we must start?

[Speaker A]   1:26:13
Yeah, I mean, you know, if you want to turn on, I mean, so, so does this what what happens in your QA environment?

[Speaker B]   1:26:21
What do you mean?

[Speaker A]   1:26:22
So do you do you have the same thing in in your QA environment? So you guys have two environments?

[Speaker B]   1:26:27
No, no, no. We haven't. We haven't move it to the QA environment. So the plan was to take this once it's in production and then duplicate it to the QA so that next time you want to change something, you start from QA. So we haven't done that yet.

[Speaker A]   1:26:43
OK, yeah, so this is more of a WordPress issue. I'm gonna put a link that I found here, right, that you could potentially look at. But as I said, I wouldn't be comfortable with you guys doing this in.

[Speaker B]   1:26:51
Now for sure. For sure.
Production environment.

[Speaker A]   1:26:56
Yeah, you see, you see, it says whether we'll we'll we'll stick. Yeah, you know, yeah, you just said it's it could just be the fact that admin has been turned off because of for security purposes, which is generally a good thing, right?

[Speaker B]   1:27:06
Yes, I I suspect.
For security purposes, yes, but I think this time they they probably did something else. What is it?

[Speaker A]   1:27:13
Yeah.
Yeah, so you see this site I've just told you also talks about this too many redirects error, right? And then it gives you a bunch of guidance around how you can, how you can potentially fix this, right?

[Speaker B]   1:27:25
Mm mm.
OK, let me let me work. Let me work on it. If it's a simple thing, then yeah, I can definitely do that. What is this now?

[Speaker A]   1:27:41
Yeah, so there's there's quite a bit of stuff that it talks about now. Now the thing you could try and do in the WP config file is to turn on debugging. But again, you know I I would rather have it that you take what you have. We we move it into a into your QA environment and you do any testing there, right? Because the last thing we want, especially since you don't have full access to.
This particular website is something failing, right? OK, we got through quite a few other things. I'll look at this. I might have a little bit of time tomorrow afternoon. I don't think you're available in the morning just to.

[Speaker B]   1:28:07
Mm.
Nah, the my mornings. I've got that. I've got the the dashboard meeting, but in the afternoon definitely I should be able to.

[Speaker A]   1:28:17
Yeah, yeah.
Yeah. So just one quick question from a costing perspective. Are you guys doing any cost analysis of how much this thing is costing you? Do you guys, if you guys OK, so you haven't reviewed you and you guys haven't looked at things anybody from Microsoft charity?

[Speaker B]   1:28:31
No, we're not there yet. We're not there yet. So maybe now we haven't reviewed it. So that's why.

[Speaker A]   1:28:41
Guys about things called reserved instances and savings plans.

[Speaker B]   1:28:46
Nope, we're not there yet.

[Speaker A]   1:28:47
OK, well, those are easy wins to save money, right? Because they're not technical, right? They're literally something where you can.
You can.

[Speaker B]   1:28:53
But the issue, the issue that we are having with when it comes to saving money, we So what we did at the organization we we we took on we we bought in quite a number of resources.

[Speaker A]   1:28:57
Yeah.

[Speaker B]   1:29:09
And we are sharing those resources. So what's happening at the moment, what we have bought, we are not using all of them at the moment. So, so maybe what? Yes, yes, yes, yes. So what what will happen is we bought resources in a in a sort of a bucket list.

[Speaker A]   1:29:10
Right.
You're talking about Asia?
But Azure doesn't normally work like that, right? So Azure is like where you, you know, you just have like a set of money, right? And then you choose what of those services you want to use, right?

[Speaker B]   1:29:34
Hmm.
No, yes, yes, yes. But what I'm saying is we've got a bucket at the moment. It's lo. It's not like when I was building the website, I get a bill saying [Speaker B], this is your bill.

[Speaker A]   1:29:50
Right.

[Speaker B]   1:29:51
Instead, that bill get get added to the resources that we have and then Microsoft will look at it and say, OK, based on what you've subscribed here, are you still within it or have you overused it? You got my point?

[Speaker A]   1:30:07
Yeah. So, so this is something that [Name Redacted] and some of our sales people need to speak to you a little bit more about, right, to understand what kind of contract you want, right. And and whether you can, I mean I I'll just show you this as as as a last thing before we leave today, right. I'll just show it to you.

[Speaker B]   1:30:16
Yeah.
Yeah.
That's good, yeah.

[Speaker A]   1:30:25
Right about why this is is generally important. OK, so if I go here and as I said, it depends on the kind of agreement that you're on and I'm not always too clued up on all of those things, right? And if we go here and I can't remember what you had, you had P2V3 or something like that.

[Speaker B]   1:30:44
Yes, yes, yes, yeah.

[Speaker A]   1:30:44
That right, you know. So if if I say app service, yeah.
Right as the add to estimate.
And let's go and select South Africa right here at the bottom Linux.
Uh, I think you are premium.

[Speaker B]   1:31:04
V3.

[Speaker A]   1:31:05
V3 or you?

[Speaker B]   1:31:07
Oh, V2, Yes, V2, Yeah. I think now we went to V3 and then we came back to V2, yeah.

[Speaker A]   1:31:12
You should preferably be on. You should preferably be on V3, right?

[Speaker B]   1:31:16
Yeah, yeah, I I can't remember, but yeah.

[Speaker A]   1:31:19
I don't know if you're P3V2 or P2V3, right? You might be. I think you're P2V3. I think you're yeah, right. So you'll see there. Yeah. So you see there's your pay as you go price, right? $281.00 a month, right?

[Speaker B]   1:31:24
Oh.
OK.
Yeah.

[Speaker A]   1:31:35
And I don't know, I think you had maybe say 3 instances, right? So you're paying $845 a month, right? If you go on the best plan reservations, that's what you're paying.

[Speaker B]   1:31:37
Yeah.
Mm mm.
Oh, the different big difference half of that, yeah.

[Speaker A]   1:31:48
Yeah, and this and this is, and this is purely a commercial thing, right? So you don't have to do technical stuff to make it happen, right?

[Speaker B]   1:31:53
OK. Oh, so this is that state. Yeah, commercial. OK, OK.

[Speaker A]   1:31:59
Yeah, you you, you, you kind of, you know, you need to be sure you're on the right agreement that supports reserved instances or pricing plans and then there's something you need to do to go into the website to say I want to say so. So you use this for for for applications or websites where you know that something is going to be running for a long period of time, right.

[Speaker B]   1:32:04
Yeah.
Yes, yes, yes.

[Speaker A]   1:32:18
Right, like Zava website is not gonna go away, right? But if you had a website, you said, hey, you know what, I'm just setting up a website for Valentine's Day and then it's gonna disappear, right? You wouldn't set up reserved instances for that because it's not running for a long period of time. But Zava website, you know, hey, this thing is still gonna survive for the next few years, right? You know for the next three years.

[Speaker B]   1:32:21
Yeah, yeah.
Mm.
Yeah.
It's not going anywhere, yeah.

[Speaker A]   1:32:38
It's not going anywhere. So in return for you saying, yes, you know what, we are committing to using this thing for a period of time because if you look at this, you'll see there's different pricing. There's one year reserved. So you think I'm agreeing to use this for a year, right. So the price is a little bit more, but still still a saving compared to 845, it now goes to 549.

[Speaker B]   1:32:54
Oh, oh, that explains. So that reserve is like 5055% discount, yeah.

[Speaker A]   1:32:57
Right. And a three-year reserve makes it down to 380, right? Yeah. And then if you use a savings plan, you know, so, so, but this is a more of a commercial discussion and then you need to do some administration. But this is normally the easiest win. If you want to save money, this is the easiest win, right? From a cost cutting, you know, the more difficult things to do obviously is.

[Speaker B]   1:33:13
Yeah, they they.

[Speaker A]   1:33:17
You know, is the stuff that we spoke about, you know, which is like, OK, you know, you keep, you keep an eye on the metrics, you reduce the sizing, you set up auto scale, you do, you know, you do performance tuning on your application, et cetera, et cetera, right. But you don't need to do any of that, right. You just need to be on the right agreement. You set it up and you make a lot of money, right. So.

[Speaker B]   1:33:37
Wow, this is a big thing. It makes a big difference. Makes a big difference. Yeah. And then, yeah, no. So actually, so we're saying Microsoft are expensive and there are ways to make it there. I mean, if they make you save 55%, I mean, that's a big saving, yeah.

[Speaker A]   1:33:37
Yeah, you know, yeah, yeah, yeah. Huge difference. Yeah, yeah.
A lot cheaper. Yeah, yeah, yeah, yeah. So you you gotta check like, you know which which services support this. Not not all of them do, right? So like, I mean you were using my you were using MySQL I think. Let me just check. So I think it's this one end to estimate.

[Speaker B]   1:33:52
Hmm.
Mm.
Yeah, yeah.

[Speaker A]   1:34:05
I don't know. Not everything supports it. Even App Service a while ago didn't support it. No, no, it's here. No, no, it's here. It will show you everything, right? But what we might not. There we go. So you'll see this one. You'll notice something, right? Yeah, you'll notice something about this one, right? This one doesn't have savings plan, but it does have reserved.

[Speaker B]   1:34:08
There it is. There it is, I think.
It's even. It's even 60%, yeah.

[Speaker A]   1:34:25
So things differ, right? But even there, big saving, right? OK, so as I tell all customers, you have an obligation to at least review this, right? Yeah, this is the quickest way to save money, right? So.

[Speaker B]   1:34:25
Oh, OK.
Uh, that's a big saving, yeah.
No, no, that's good. Yeah.
No, that that's a good one. I think do that. But also we also need to do this in conjunction with how to optimize now that we've migrated and we're there, how do we make sure that we can, you know, optimize the environment and also in terms of is it, is this like you're saying in the CPU?

[Speaker A]   1:34:44
Yeah.

[Speaker B]   1:35:02
If you are using 10%, is that optimal or do we need to re we can reduce it and let it sit at 20%, you know? Hmm Yeah.

[Speaker A]   1:35:08
Yeah, yeah. Those are the things you should look at, you know, to be able to say, you know, what do you need to downsize, upsize, you know? But then, yeah, you need people to who keep track of these things, right? And then can advise, hey, you know what?

[Speaker B]   1:35:18
But we need, but we need those metrics, no? We need to find a way to turn on those monitoring thing.

[Speaker A]   1:35:21
Yeah.
Well, those metrics are already there to to to to send them to diagnostic logs is a couple of tick boxes, right? It's it's not a big issue, right? You know, it's a couple of tick boxes, right? OK, OK.

[Speaker B]   1:35:29
OK. OK. Yeah. Yeah.
But yeah, let's let's see if we can get that one going as well. Yeah, that will that will help us a lot because especially if we can get those analytics that are similar to Google Analytics. Once we up and and running, it will be nice to be able to to look and say OK, how we doing ourself here.

[Speaker A]   1:35:50
Yeah, I'll I'll do some homework on that tomorrow, all right. And maybe I'll also ping that other partner to see whether they did get open telemetry. Usually there's some plugins that you can use even for WordPress. There was some App Insights plugins, but the industry's moved away from our.

[Speaker B]   1:35:55
Hmm.
Yeah.
Hmm, yeah.
Yeah.

[Speaker A]   1:36:10
We used to have like a proprietary SDK for App Insights. So App Insights still exists, but we now recommend that you use something called Open Telemetry. That's a standard, right? So you can, you know and you know, so I'll I'll see if I can do some research on that tomorrow.

[Speaker B]   1:36:14
Yes, yes, yeah.
Yeah.

[Speaker A]   1:36:27
Because that is very, very useful, right? I turned it on for another customer and yeah.

[Speaker B]   1:36:29
[Speaker A], you see. Yeah, you see, [Speaker A], we we're going somewhere now. This is all I need to see. I didn't need rocket science. All I want is the stuff that you're talking about now, you know? Yeah, step by step. That's all I'm saying that, you know what? Because I don't know what's happening on the Azure space and what's happening on the WordPress. I need someone.

[Speaker A]   1:36:36
Yeah, step by step, step by step.

[Speaker B]   1:36:49
We will live in that way to come and say, OK, this is what we can do to get things going, you know?

[Speaker A]   1:36:56
[Speaker B], good working with you. Thanks and have a good evening and I'll ping you tomorrow morning about confirming the time for about half an hour tomorrow afternoon. I got another meeting around.

[Speaker B]   1:36:59
Yeah.
Yeah, I'm available from. I'm available from 2:30. So yeah, from 2:00, I think it's, I think it's 2:30 now because someone is.

[Speaker A]   1:37:09
2:00 or 2:30.
I'll I'll check with you, right. I might have just about half an hour between quarter past two and quarter to three because I come back from [personal activity] around 2:00 or so and then I got another meeting at 3:00, but but I'll I'll send you a note tomorrow just to confirm the time. OK.

[Speaker B]   1:37:17
Yeah.
Yeah.
OK, let's let's just confirm if if we need to do that. But yeah, the only issue I've I've got that's pending meeting like from 9:00 to 1:00 which I I dread, yeah.
Yeah.
