Kickoff review of Zava website - Meeting Recording
[Date Redacted]
59m 17s

[Speaker A] started transcription

[Speaker B]   0:05
I was just going through this best practice, but this is more for WordPress. So that's not where we are going so far.

[Speaker A]   0:11
Yeah, yeah, yeah, yeah. That's more WordPress specific.

[Speaker B]   0:13
OK, so we're not going, we're not, we're not going into the details now. We're not zooming in. We're still up, I suppose.

[Speaker A]   0:18
Yeah.
Yeah, yeah. So we're the, yeah, the WordPress is the inside. So we won't really be looking too much at the insides and we'll just comment a bit on that at the high level. But yeah, that's the insides. We're more gonna look at what I would call the outsides.

[Speaker B]   0:26
Yeah.
Yeah, I you you put Microsoft skills.
But let's see my my website. Actually that's why I said the not able to give you someone because the guys that I normally work with have done truths down. So I should the problem.
It's a problem. So can you see my screen?

[Speaker A]   1:04
Yeah, I can see your screen.

[Speaker B]   1:07
But this one is oh, the other thing. Yeah, we wanted to to to make sure no one can come in directly to you. I need to to to resolve this problem. But yeah, something else.

[Speaker A]   1:19
That one is what what we call the SCM website. So I don't know what. Yeah, why is it? Why does it say to go to SCM like that? That's a bit weird. OK, So what is the? So let me just firstly understand a few things. So in this one subscription, what what do you have? Do you have three different?

[Speaker B]   1:37
So we've got that.

[Speaker A]   1:38
Resource groups for for for dev prod and for like I mean do you have three different environments or or two environments representing prod and non prod?

[Speaker B]   1:50
OK, let's start somewhere. So we've got one environment which is just prod on the resource group, right? I I think so. I don't think we've got more. Do we have a test?

[Speaker A]   1:59
OK.
Well, let's just, yeah, so let's just, yeah. So some people will put, you know, some people will put a a resource group, I mean a different, a non prod environment, a different subscription. Yeah, I go to resource groups and others will put it into.
Into the same subscription, right? So there we go. There's J. Yeah, there's non prod, right? There's the yeah, they just where your thing is non prod web.

[Speaker B]   2:20
Mm.
Where you seeing it?
Oh, that's a prod and non-prod. Yes, yes. So yeah, we did. In case we need to have some QA and then we'll put it there. Yeah. So that's the idea. Yeah.

[Speaker A]   2:36
Alright, so let's just start looking at prod for the time being. Alright, so let's just look at prod. OK, so so the.

[Speaker B]   2:43
You want me to stick, stay on the resource group or must I go in now?

[Speaker A]   2:46
Yeah, we can go into the. Let's go and look at the resource group for prod. I just wanna see what's in there.

[Speaker B]   2:50
Uh, OK.
But this where is the resource group report.

[Speaker A]   2:57
Yeah, there we go. All right. So, OK, so this is interesting.
OK, so this is a bit interesting to me because I I see it says front door there, right that you have front door, your front door. You've got a private DNS zone as well. You're using e-mail communication services. There's 41 resources here, which is quite a bit just OK, so there's a private DNS zone. Let's go to Step 2 there.

[Speaker B]   3:28
Where's the tool?

[Speaker A]   3:29
I'm sorry. I not step to page two. There we are. Yeah, sorry.

[Speaker B]   3:31
H2 OK.

[Speaker A]   3:37
OK. You also have, you also have three app service plans, which is a bit interesting, which is going to cost you some additional money, right?

[Speaker B]   3:38
I just.
No, we didn't have the things. The app, the app, app service plan was caused by. Let me show you.

[Speaker A]   3:50
Yeah.

[Speaker B]   4:06
You see when we come in here.

[Speaker A]   4:07
Yeah.

[Speaker B]   4:08
We've got. So what happened is we we had where we come from. We had some sort of directory inside one website. So these directories had different databases.
But when we came to the Azure stack, it didn't give us an option to have one app service with three databases.
It forced us to have a sub site.
Well, we needed to to to create this app services because there was no way we could have like some subsides inside 1111 app service. For some reason Azu didn't allow us to do that.

[Speaker A]   4:54
E.
OK, if I understand it more a little bit, but let's just go back to where you were, right? Because there's a difference between an app service and an app service plan, right? And if you look there, you'll see, yeah, you've got 3 app service plans. You've also got 3.

[Speaker B]   5:09
Oh, this is a plan. OK, OK.

[Speaker A]   5:15
What seems to be 3 e-mail communication services, right? So there seems to be quite a bit here, right? That's why I was a little bit confused by seeing 41 items. What's on what's on page three? What's on page 3?

[Speaker B]   5:19
Yeah, mm.
Hmm.
Oh yes, yeah, I know it's, uh, you're right. And in front door and point private DNS as database.

[Speaker A]   5:36
Yeah, I guess.
Well, what's on Page 3?

[Speaker B]   5:43
The the network and the app services now.

[Speaker A]   5:47
See, there's another app service. OK, OK, I can understand that maybe you need multiple app services, right? OK, then there's an app service certificate. There's a key vault, which is good, right? So there's a key vault and then what's on page 4?

[Speaker B]   5:53
Mm.

[Speaker A]   6:04
Beach 4.

[Speaker B]   6:05
Just the last ones. Just got the storage. Yeah, storage accounts. Why two? Let me see.

[Speaker A]   6:07
Is a couple of storage accounts.

[Speaker B]   6:14
It's actually three of them as well. So it seems like this app services, they are somehow, uh, um, connected back to app service, app service plans.

[Speaker A]   6:28
Yeah. So, so I mean, so I mean, yeah, I wanted to first look at security, right. You know, because I think that was the part that was most concerned, you were most interested in, right. But just at a high level, when I first look at this, it seems quite messy, right. I mean, I'm seeing a lot of app services, a lot of app service plans.

[Speaker B]   6:34
Mm.
Yeah, yeah.
Hmm.
Yeah, the plan. Lot of.

[Speaker A]   6:46
I'm seeing, yeah, I'm seeing both Appgateway as well as Front Door. So it's getting a little bit confusing then in terms of what all of this is doing, right? All right. So do you know which is the main website? I assume it's the one that says Zava there, that one there.

[Speaker B]   6:58
Hmm.

[Speaker A]   7:06
You said the one.

[Speaker B]   7:07
But yeah, this is the main. This is the main one, yeah.

[Speaker A]   7:09
OK, so let's click on that. Let me just have a look at that.
OK, so that's your container image there. Let me see on Microsoft. We just got to see that's. I got to double check to see whether that is fully up to date, right? OK, so there's your app Service plan. Just click for me on that app Service plan. So is it right? I'm just going to be poking.
Around looking at various different things. Yeah, you can click on that.
OK, so you do have zone redundancy enabled, so that's good news, right? So you do have zone redundancy. So OK, so that's good. Let's go and look at your your settings there. I just want to check a few things there.
So let's look at environment variables.
OK, and then just click Show values.
So there is a CDN endpoint, right? So it indicates that it is using a CDN. All right, so you'll see here right that your database password and your username.
Is clearly visible, right? So even though there's a Key Vault sitting there in the background, it's not actually using the Key Vault, right? And so this is the way we initially configured this WordPress environment, right? That it wasn't using Key Vault. We would sometimes, yeah, well, it wasn't, yeah, and we would recommend normally that.

[Speaker B]   8:38
Yeah.
Oh, OK mm.

[Speaker A]   8:53
You change it and also you'll see that it's connecting to the database using a password, whereas we normally recommend that you look at something called a managed identity. So from a security perspective, there's certainly two things we would recommend that you look at in terms of.
You know how you access that, right? OK, so that's one little easy finding. Let's let's just click there on top where it says search there on the left hand side and just type networking there.

[Speaker B]   9:16
Mhm.

[Speaker A]   9:32
Yeah, I click that.

[Speaker B]   9:34
And tweaking or different?

[Speaker A]   9:35
Yeah, yeah, yeah, yeah. The networking on the left. No, notice below it. Yeah, just click that.
OK, so yeah, you'll see that public network access here is turned on, right? So usually, you know, we we would recommend that if you are using something like front door or if you are using app gateway that you turn this off and then you come in through a front door, right?
Yeah, there's no private endpoint. Now it says optional inbound services, Azure Front Door. OK, so you do have Azure Front Door there. OK, so OK, so this is good. Yeah, click on that.

[Speaker B]   10:18
Oh, oh, it's a it's a big thing. OK, oh.

[Speaker A]   10:21
Yeah, that's fine. Yeah, no, it's fine. Yeah, that's fine.

[Speaker B]   10:24
There's no front though.

[Speaker A]   10:27
OK, so it looks like it was, I don't know, semi configured or something then. OK, click cancel. Yeah. So when I spoke to [Speaker C], you know when I spoke to [Speaker C], he indicated to me that he that he actually used Appgateway, right? And yeah, you'll see that there's also no just click there. It says public network access enabled with no access.

[Speaker B]   10:34
A stranger.
Yeah.

[Speaker A]   10:47
Yeah, you see this is like totally open, right? Yeah, you'll see there the site access is a fully allow. Click here on where it says advanced tool site.

[Speaker B]   11:02
So, So what is this? What are we saying here?

[Speaker A]   11:07
Yeah. So what this means is similar to what I showed you the other day, all right. So so pattern that we normally like from a security perspective is 1 whereby you know you allow your traffic to come in from front door app gateway.

[Speaker B]   11:07
No way.
Yeah, yeah.

[Speaker A]   11:24
And then you're yeah, you don't come directly. Right now this thing is enabled directly from the Internet, right? Which isn't. It's not the end of the world, right? But what we would like to do if you are using Front Door App Gateway.

[Speaker B]   11:24
Yes. And you don't come directly. Yeah, yeah.

[Speaker A]   11:40
Is we would actually try and set up a rule to only allow it to have access from Front Door or App Gateway, right? So I have another customer like this right that that has got public network access turned on, but we've set it up in such a way that you can only access it through Front Door, right? So we've set up this access restriction.

[Speaker B]   11:49
Hmm.
Hmm.

[Speaker A]   11:59
You know, in a way that, yeah.

[Speaker B]   12:02
No, no, actually OK because where we started this conversation was to access the the back end which is the which is where we are right. You you you you can access it using the what do you call it the the the Azure link but.
People from the network outside, they must come in via the what they call via the public DNS.

[Speaker A]   12:29
Yes, correct. So right, right now they were able to access both, right. So just, I mean to show it to you again, if we go back to your ZV prod website, all right, yeah, if you click there and then.

[Speaker B]   12:33
Uh.
Yeah.

[Speaker A]   12:44
Yeah, here's the web app and you click on that you if you put the default domain into the chat window.
Right. I'm sure if [Name Redacted] and I, yeah, yeah, yeah. So, so, so in this, yeah, so, so, so, so you know, yeah, we want to be able to to turn this off, right. So that, you know, people can't access this.

[Speaker B]   12:59
No, you did. You did. You did test this last time. Yeah, you were able to access it. Yeah.
Or restricted? Yeah, only me on the when I'm inside the network or something.

[Speaker A]   13:15
We, yeah, we don't even really want that, right? Or we can set up some kind of exit. Well, yeah, if it's a, as I said, the the, the best case scenario is normally where we make it a a private endpoint. So when it's private, it means that yes, you can access it from your network.

[Speaker B]   13:26
Hmm.

[Speaker A]   13:35
Right. But not from anywhere else, right. But yeah, right now it's right now it's it's there's two issues. A, it's it's it's public, but B, there's also no access restrictions, right. So at a minimum as step one, you know we want to be able to allow.

[Speaker B]   13:37
Yes, yes, yes, yes.
Oh, mm.

[Speaker A]   13:52
We want to be able to set up an access restriction. Let's just go back into Azure. Let's go in and look at your database. Let me just go back to environment variables. I just want to see what this is connecting to. I just click show values here again.
So it is connecting to that one there, [Resource ID], right? So that that's your database there, right? So let's go back to the resource group.

[Speaker B]   14:22
Um.

[Speaker A]   14:29
Yeah, you can click on ZV Prod website. Click on ZV, yeah.

[Speaker B]   14:31
On that.
Mhm.

[Speaker A]   14:40
Yeah, OK. Just click on type thing. Just click on type so we can sort it by type. Then the way you were on the right hand side. On the right hand side. Yeah, yeah, just Scroll down. Yeah, yeah, just yeah, put that up. Scroll that up.

[Speaker B]   14:49
Right hand side.
Oh, OK.

[Speaker A]   14:56
Yeah. And then you'll see this type there. So just click on type so we can just sort it by type. OK. Yeah. So as you can see, three app service plans you also have, yeah, this needs to be cleaned up, right? It's got A, it's costing you money, but B, it's also creating some degree of confusion.

[Speaker B]   15:00
Oh, OK.
Yeah.

[Speaker A]   15:12
As to what is going on, right? But let us go down South. I saw two.

[Speaker B]   15:15
Yeah, because it's a it's a website. So I mean, yes, this one they can agree, they can live on the same plane, yeah.

[Speaker A]   15:19
Yeah.
Yeah, so you'll see there you've also got two. How many do you have? Because those don't look. Neither of those look like what I saw. Click on page 2.
Yeah, you see the Azure database. So so you have three databases. It almost looks like somebody configured this thing three times because everything is is is in. If you look at it, it's in duplicates.

[Speaker B]   15:36
Uh, this is the one is there mhm.
Wait, wait, wait, wait, wait, wait, wait, wait. There's something's not making sense here, right? No, we have three databases because we've got 33 app services, each one with its own database. If if I'm not sure if that's making sense now based on what you're saying.
Or what do you see?

[Speaker A]   16:04
Yeah, I I've got to understand that a little bit better and and try and understand why that's the case, right. But what what seems like what happened here is that we ended up like in that WordPress service that we've got, right, we end up configuring an app Service plan for you.

[Speaker B]   16:11
Yeah.

[Speaker A]   16:20
We end up configuring a database, an Azure database, a communication service, et cetera, right? And it seems like we've created three of everything for you, right? So for example, right now the database that that one was connecting to. So I don't know how all these different databases are speaking to each other.

[Speaker B]   16:27
Hmm.

[Speaker A]   16:39
Right. It will be a bit of a different discussion. All right. Yeah. Yeah. And at the same point, you've also got potentially, I don't know if you've got 3 front doors, right. But you definitely, you've got an app gateway, all right.

[Speaker B]   16:40
No, they are not. They are not speaking to each other at all.
OK. All right. Let's, let's go. Let's go back. Let's go back here so that we can. Let's start from here. Uh, come on. Why is this thing here now? Come on, move, move away.
How do I move this thing now? Why is it there?
How do I move this window? Oh, you probably don't see it. OK, so like I said, the the main thing is we've got three websites, right? We've got the main one, we've got the SCM and then we've got the carriers.

[Speaker A]   17:21
Yeah.
What is SCM if I may ask?

[Speaker B]   17:26
SCM is is the one dedicated for our tenders and all of those.

[Speaker A]   17:33
OK.

[Speaker B]   17:34
So that that had its own database from where we're coming from because where we're coming from, we had some performance issues and then they ended up splitting the database, putting SCM separately because that was getting hit more than anything else and then it was affecting the main.

[Speaker A]   17:40
OK.

[Speaker B]   17:54
Website access. So on the older system, rather than getting more resources, what they did, they they split the database and they they they created what we call a subdirectory.

[Speaker A]   18:09
So is this also a WordPress website?

[Speaker B]   18:12
It was a WordPress. Yeah, no, all of these are WordPress website. They are actually the same. The only difference is we couldn't have these databases all sitting under the main one.

[Speaker A]   18:26
OK.

[Speaker B]   18:28
Because the the azoo didn't allow us to have, you see, like when you are here, right?
So let me let me show you this.

[Speaker A]   18:37
Is this something [Speaker C] helped you with? Because I can, yeah, I'll speak to [Speaker C] and try and get a little bit more detail about.

[Speaker B]   18:38
Yes, yes, yes, yes. Now, so, so this is, this is what was happening. Hang on a second, I'll show you now.
So you see this thing in Saint Zava SCM, right?

[Speaker A]   18:53
Yeah.

[Speaker B]   18:54
Um, So what we're trying to do?
Actually, let me go, let me go to the to the normal one.
Not that one, man.
Zava. Yeah, this one.
It's our website now.
Oh, don't want to move it.
Oh, I said. I didn't say. What? OK.
That's our website. Yeah.

[Speaker A]   19:42
Oh, all right. OK, so I see you've got a website called SCM Zava.example.com and that one is currently got an issue on the website.

[Speaker B]   19:50
Yes. So what used to happen here or where we coming from? Who left Zava slash SCM, right. But when we come to to to the Azu side, it didn't allow us to to be able to do this.

[Speaker A]   19:58
Yes.

[Speaker B]   20:06
So we had to end up. So for some reason we were trying to migrate where we were to here, but when we come to a zoo, it didn't allow to have subdirectories.

[Speaker A]   20:06
Oh.
OK, I see what you mean. OK, I'll do some research on that.

[Speaker B]   20:17
Yes. So we ended up saying, OK, as a, as a, what do you call it as a temporary measure, let's just create them so that we we finish the migration.

[Speaker A]   20:30
OK, but this one is currently broken as well, right? SCM to Zava. That is not working.

[Speaker B]   20:35
Yeah, if you come in here, you'll see that we've got SCM. I'm not sure if you can see. Just a moment. Oh, you've tried it. I wanted to see. Yeah, it is. So this one is broken and then the carriers is broken as well.

[Speaker A]   20:41
Yeah, no, I've tried it on my side as well. I've gone to SCM dot, yeah.
Do we know why they broken?

[Speaker B]   20:55
Yeah, so there is some WordPress issues that that is affecting them somehow.

[Speaker A]   21:05
OK.

[Speaker B]   21:05
So I need then a web press expert to to assist me to fix them.

[Speaker A]   21:10
Yeah. So, so my general recommendation, right, is, you know, it's kind of like one, but it's also three, right. You know, and generally we recommend that, you know, a resource group should live and die together, right. So in other words, if you.

[Speaker B]   21:18
Yeah, yeah.
Yeah, yeah, yeah, yeah, yeah.

[Speaker A]   21:27
You know, like if you're killing the resource group, then the entire app goes with it, right? Now if we're regarding SCM and careers as two separate entities, then then really I would recommend we we put them into two separate resource groups, right, if that's the way we're looking to manage them.

[Speaker B]   21:37
Yeah.
No, no, no, no. If we can, let's bring them together because it's one website.

[Speaker A]   21:44
Right. Um.
Yeah, but right now you're saying, but right now we're saying that they've been kept in separate databases, right? So is it separate WordPress instances or one WordPress instance?

[Speaker B]   21:57
Oh, no. At the moment it's separate WordPress instances. That's why you say three.

[Speaker A]   22:00
Yeah. So you see, yeah. So, so, so, so, so we wouldn't really want, you know, because they were separate WordPress instances. We want to keep them separate so that, you know, if you modifying one that you don't, you know, affect the other environments, right. It's it's a bit of a philosophical discussion to a degree.

[Speaker B]   22:16
OK.
Yeah.

[Speaker A]   22:20
Right. OK. But that that probably explains now why you've got. So you're saying the three app service plans is one for the main website, one for for for supply chain and one for careers.

[Speaker B]   22:25
Yes, one for supply chain which is SCM and then one for carriers, yeah.

[Speaker A]   22:31
OK. All right. That makes it. So let me just, let me just have a quick look then and let's just say we go to careers.

[Speaker B]   22:37
Oh, you OK. Still there, OK.

[Speaker A]   22:39
Yeah, there we are. Yeah, go go there to. Yeah, I see even the names are not very good. No, not here in Azure. Let's go to Azure.

[Speaker B]   22:46
You see what we ended up doing? We ended up putting them like this because we couldn't say Zava dot C or dot Z slash carriers, you see. So that's why we struggle with it. Yeah. So you want me to go back to carriers? Will it take me back?

[Speaker A]   22:48
Yeah, you. Yeah, I see what you're doing. Yeah.
Yeah. And then I get it. Yeah, yeah.
Yeah, OK.
Yeah, OK, you're already there, right? So you'll see in this particular one that careers is is actually running. OK, well, SCM, you'll see SCM is actually only running on AP0V3 and it's only got one instance, so it, you know, so it's not probably using zone redundancy, right?

[Speaker B]   23:05
No, this is SCM.
Hm.

[Speaker A]   23:19
Um, also tell me do.

[Speaker B]   23:19
Oh, it's not using zone redundancy. Why? OK.

[Speaker A]   23:23
Yeah, if you click on it, yeah, if you click on it there, you'll see it's only an instance count of one, right? So normally we need a minimum instance count of two. We did modify this at some point. Previously you had to have three, but we did modify it where the instance count now is.

[Speaker B]   23:28
Yeah, yeah, yeah. OK.
Oh, no, no. Wait, wait, wait a second.
Mm.

[Speaker A]   23:41
Your your main website is got zone redundancy your main web.

[Speaker B]   23:43
No, I want to check that actually and then because I'm now I'm puzzled in terms of why will it have been different unless if.

[Speaker A]   23:52
Yeah, they probably want, they probably want to save you some money. So they went with the lower, they went with the cheaper SKU in one instance. You know, if you're not, yeah, it depends on the the amount of traffic you're getting as well as the nature of the website.

[Speaker B]   24:04
Yeah, that that's what I'm saying, that SCM is actually the busiest one. So I'm, I'm surprised why we didn't, but it's fine. OK, that one is slow. I don't know what happened.

[Speaker A]   24:10
Yeah. OK. Yeah. So, yeah. So, yeah, yeah. So that that's something then to go and look at, right. So SCM right now is is on the lowest SKU, much lower. It's the lowest premium SKU, right. And it's only got an instance count of one.

[Speaker B]   24:18
Yeah.
Hmm.
Hmm.

[Speaker A]   24:26
Right and and in.

[Speaker B]   24:27
Yeah.

[Speaker A]   24:30
Yeah, and obviously, so let me just check here. OK, so here's let me just see. Let us go up a little bit. Just scroll up on this page on overview. I just want to check. OK, so it is in the same resource group. OK, so that that explains why you've got 3 app service plans.
Uh, I mean technically.
You can have one app service plan shared between the three instances, right? But that's something we've got to look at carefully as to whether we want that or we don't want that, right? So we could put all three websites in the same app service plan if it makes sense, if there's enough capacity and in that case you could have three instances as well.

[Speaker B]   24:54
Hmm.
OK.
OK.

[Speaker A]   25:11
Right. Also as I said, you're ending up, you see some of the stuff what you have to do is a little bit of manual configuration, right? Is it for example, right now by default, I think the way they set it up is we spun up 3 instances of that WordPress instance.

[Speaker B]   25:12
OK.
Hmm.

[Speaker A]   25:28
So it ended up giving you three of everything, all right. But if you want to manually configure things like if we went into environment variables here, right under Zava SCM, if you click the environment variables, you'll see it will point us to if you click the under show values, right?

[Speaker B]   25:30
Yeah, yeah.

[Speaker A]   25:45
It will show you the database host and the database name and the password, etcetera. Now there's nothing stopping us from going into one of the database hosts and assuming that MySQL supports creating additional databases. We could add additional databases and host all of our database on one database host.

[Speaker B]   25:50
Hmm.

[Speaker A]   26:05
All right. But that'll require some manual reconfiguration, right? You know, and in that case, instead of three databases, three different database servers, you'll end up with one database server, right? Yeah, correct. Yes. Yeah. And then it's only, you know, so right now what's going to obviously have to happen is.

[Speaker B]   26:13
Yeah, one, which makes sense. You've got one database server running three databases. That makes sense. Yeah, that makes sense.

[Speaker A]   26:24
People will need to connect to three different databases, so let's just go and look at the databases. By default, the databases, we do set it up in a reasonably secure fashion and I think this is done OK, so it looks like they're not using a managed identity here, but just click there on. Yeah, let's go to the resource group and let's just go look at the databases.

[Speaker B]   26:28
Yeah.

[Speaker A]   26:44
Base.

[Speaker B]   26:48
What is our resource? Where did it go to?

[Speaker A]   26:51
Yeah, we can. Yeah, there we go, put on the web.
Yeah.
OK, so yeah, I just said you got three. So tell me, are you guys sending out emails? Are you guys? Do you guys send out emails from from this websites?

[Speaker B]   27:09
That was the idea, yes, to to to send for people to send that e-mail.

[Speaker A]   27:15
Yeah, so same thing with e-mail communication server, right? We can technically try and reduce it down to one right. In fact, what I recommend, yeah, what I in fact recommend for many customers is I sometimes tell them to put Azure Communication Services.

[Speaker B]   27:23
Yeah, yeah, yeah. No, actually, it should be one. Yeah, it should be one.

[Speaker A]   27:32
In a totally different resource group, right? Because it ends up that often.

[Speaker B]   27:35
Yeah.

[Speaker A]   27:38
Azure Communication Service can be a shared service, which can get used. Yeah, because it's a service that sends e-mail, so you can use it now from multiple different sites. So instead of you spinning up lots of different communication services, we just spin up one. So technically we could even look to.

[Speaker B]   27:41
Yeah. Oh, yeah. It's supposed to be, actually, yeah.
Yeah, hmm.
Yeah, yeah.
Yeah, so actually we could have created one and just say J what e-mail or communication or something.

[Speaker A]   28:01
Correction. Yeah. So, you know, yeah. So right now again, you have three here, right? But let's just go and look at the database. So let's click on one of the database servers there. Yeah, click type. Let's go to the one that was, I guess, the main one, which is on the next page, that BF one. Yeah, let's click on that.
OK. And then let's just click on on networking day.

[Speaker B]   28:27
Your vision will will lose connection. What vision are talking?

[Speaker A]   28:32
Yeah, So what they're talking about is that MySQL version, you see there, it says it's an 8.0, you know it's an 8.0, right? So it needs to be upgraded I think to 8.4, right? You know, so yeah, so so that's why, you know, so you should, you should just look to get that done before May 21st.

[Speaker B]   28:40
Yeah.
Uh, OK, OK.

[Speaker A]   28:50
I mean, I did, yeah. It was funny. I worked with another customer and I saw this note and yeah, we ended up upgrading it to 8.4 and then it ended up being that there was some kind of, you know, there was, yeah, there was an issue with, yeah, no, there was some issue with like the logins, right? Like the way the kind of logins at MySQL.

[Speaker B]   28:54
Hmm.
Dependency or or customization? Yeah.

[Speaker A]   29:10
Supported right that we had to go and fix, right. So yeah, so it wasn't a hard fix, but you know, I was surprised by it, you know, caught us a little bit off guard. We thought there'll be no, no, no. So why I'm saying that, yeah, it's.

[Speaker B]   29:14
Yeah, OK.
Hmm.
No. Yeah, because normally they are not supposed to do that. Yeah.

[Speaker A]   29:25
Yeah. So I'm saying that in in your nonproduction environment, go and upgrade it and test it, right. You know, just to make sure that everything is is good here. All right. OK, so let's just go, let's click on, let's just first type in network there on the left hand side.
Yeah, click that networking.
The subnet is delegated subscription virtual.
She's enforcer, so see now this is a bit interesting. I've seen, I've seen this elsewhere as well.
OK, so.
So.
We can download to disable virtual networks. OK, so it is sitting in a. OK, so this is sitting in a virtual network. It's not showing me the option. I guess that's probably because it's not on, right?
Um.

[Speaker B]   30:28
Oh, you mean? What do you mean it's not on?

[Speaker A]   30:28
Yeah, so is it?
Yeah, which is a good thing, right? So you usually you can go and see it. Like I'll try and show you my screen. Let me just get the so I did see this elsewhere, but it looks like maybe when you when they configure this, but I'll just show it to you. So this is a good thing in general. It means that your database is not on the Internet.

[Speaker B]   30:33
Uh, OK.
Yes, yes, yes, yes, yes.

[Speaker A]   30:50
Right. But but what that also means is that technically you will not be able to, you know, yeah, you know, you need to make sure that you can only connect to it from like some private endpoint. Although the part that confuses me there is the part that says.
Um um.
It says move to private link, right? Yeah. So I'm a little bit surprised why it says that, right? So if you look at like my environment, which is kind of a, it's kind of a replica of another customer that I'm helping with, right? And if I to type in network.

[Speaker B]   31:11
Yeah, that's what I'm looking at. I'm like, what's going on now?

[Speaker A]   31:25
Yeah.
Why is it? Oh, OK, yeah. No, no, no, no, no. What happens? No, no, no. What happens at Microsoft is they automatically shut down our our database. Yeah, like in our subscription, they they shut it down, you know, for various reasons. So that's why I'm unable to click to, you know.

[Speaker B]   31:38
You're on the wrong side. Yeah. Oh, there it is. Yeah.
Or your test environment. OK, yeah.

[Speaker A]   31:54
But if I had to go and click on networking, once it starts, it will show me that I can access this database on the Internet, which is generally not a good thing, right? And it seems like in your case, in fact, you can see the right connectivity method public. In fact, let's just look at yours again. Let's just share your environment. I just want to see what yours says when we go to overview.

[Speaker B]   31:54
OK.
Yeah, you don't. Yeah, you don't want to do that.

[Speaker A]   32:18
Oh yeah, click guys, remove the network there with the net W Just remove that no no in that text box on the left hand side.

[Speaker B]   32:26
Oh, yeah, OK.

[Speaker A]   32:27
Yeah, yeah, I just remove that and then click on overview.
Oh.
Yeah, properties. Yeah, click on properties. Click on properties.

[Speaker B]   32:37
Where were we?
Oh, it moves far. OK, yeah.

[Speaker A]   32:44
Yeah. So you'll see there it says private access Vnet integration. All right. Yeah, yeah, yeah.

[Speaker B]   32:47
Yeah. Oh yeah, it said private access. Why will it say move to add to private? Strange. Um.

[Speaker A]   32:52
No, that's right. So by default, when we do set up that WordPress environment for you, we do set it up as private, all right. And as I said, that's a good thing, all right, because it means that your database is not on the Internet.

[Speaker B]   32:59
Yeah.
No, that's cool, yeah.
Hmm.

[Speaker A]   33:08
And we don't really want it to be and we don't want it to be on the Internet. But what that does mean is that if you do want to connect to your database directly, you'll have to connect to it from this private environment, right? You'll have to go through a jump box or through Bastion or assuming that your.

[Speaker B]   33:08
No, it's not. Yeah.

[Speaker A]   33:27
Your Zava network is connected to Azure. You'll be able to connect to it from there depending on how that is set up. But you wouldn't be able to regularly connect to it from the Internet, which as I said, is a very good thing. So that is fine. Let's just click the on security on the left hand side. I'm not really too much of A database guy, but it's going to have a quick look there.
OK, so yeah, let's look at identity.
OK, so there's no. I don't think you need a managed identity for this one. Let's look at database encryption.
OK, so this is fine. All right. You can use a service managed key. Let's look at authentication. I don't think there's much for the authentication. Yeah, so this is something you can look at, right? So you can see that. Yeah, so.
I've got to see whether we've upgraded our WordPress to support managed identity and intra authentication right? So what this allows you to do you know and the third option is normally a good option. All right is you know you you. So right now the way you're connecting to the database is with the normal username password.

[Speaker B]   34:28
All day on time.

[Speaker A]   34:39
But if you turn on Entra authentication and if you give people access based upon the Entra credentials and they can log in with that, then you also then don't need a password because we're using that. Yeah, that is a better way, right? So for example.

[Speaker B]   34:39
Yes, yes, yes.
Yeah.
Uh, that's bet. It's a better way of managing the password, actually, yeah.

[Speaker A]   34:56
You know, we would often like while people are supporting both environments because you might have some old systems like WordPress that still depend upon username, password, right? So in that case we would support both MySQL and Intra and then you and then you'd go into Intra administrators end and for example add yourself and other people.

[Speaker B]   35:03
Yeah.
Yeah.
Both of them, yeah. Mm.

[Speaker A]   35:16
Right. OK, let's go and look at Defender there. So I wouldn't turn anything on here, right? Do anything you want to do. Yeah, yeah, you'll see. Yeah, yeah, yeah. And you can. I think you can go in. I think you can also add a group there. Normally you can only put one thing there, and I think you can add a group. Let's go look at Defender there. Microsoft Defender for Cloud.

[Speaker B]   35:20
OK. No, no, I'm just trying to. Oh, yeah, that's where you put in the thing. OK, OK. I wanted to see that.
OK.

[Speaker A]   35:43
OK, so this. OK, so it doesn't look like you've turned on Defender, right? So this is something you guys should potentially look at. All right, so Defender, we can let one of our colleagues come and speak to you about Defender and what it provides, right? So you know you.

[Speaker B]   35:48
No.
No, but we have defender. I wonder why we didn't. Maybe we just need to put it in there.

[Speaker A]   36:00
Yeah. So, yeah, so it's not turned on here. We can go back and see whether it's turned on for app service as well or if it's the other one to look at. Yeah, so.

[Speaker B]   36:06
We must get must get [Name Redacted] to come and and and assist us here.

[Speaker A]   36:12
Yeah. So while we're here, let's go and look at monitoring. I just want to see if and then we can go back to the app service and look at that as well. So let's look at diagnostic settings.
OK, so there's no diagnostic settings here, right? So normally we we would also recommend, for example from a security perspective, if you click, we won't do it now. I'm just going to show it to you. If you click a diagnostic setting, right, you know one of the things you can turn on there is the MySQL ordered logs, right? So sometimes.

[Speaker B]   36:45
Yeah. And and yeah, I would probably need that. Yeah.

[Speaker A]   36:47
Yeah, correct. Because sometimes this is actually regarded as an audit finding, right? You know is is. So let's go and look at the same thing for App Service. Let's go and look at App Service and and check the same thing. Let's go and look at the Defender and.

[Speaker B]   36:52
Yes, yes, yes. Yeah, they will. Yeah.

[Speaker A]   37:05
Um.

[Speaker B]   37:07
Hey, which picture am I?

[Speaker A]   37:09
Yeah, it's because we sorted it by type. Yeah. So that one there. OK, let's go and look at. Yeah, let's go out to monitoring. Yeah, let's go to monitoring.

[Speaker B]   37:12
Mm.
What's the quality?
Or it doesn't monitor enough security.

[Speaker A]   37:22
Uh, no. Yeah, well, we have to get both and then to get diagnostic settings.

[Speaker B]   37:28
Nothing yet as all.

[Speaker A]   37:28
Yeah, so you're also nothing has been set up, right? So none of these things are are are going anywhere, right? So we we are we.

[Speaker B]   37:32
OK.
Yeah, you've got antivirus, you've got HTTP logs, you've got access audit logs. Yeah. So I will need those things. Cosi. I will be in trouble from troubleshooting point of view, yeah.

[Speaker A]   37:38
Yeah, there's there's the ordered logs, IP, et cetera. Yeah. So, so right now from a troubleshoot, yeah.
Yeah, for a more troubleshooting as well as an auditing perspective, that might be a bit of an issue. Just yeah, click back there, yeah, ZV Prod website and just type in then defender.
Yeah, they didn't get. No, no, not that site on that other search bar. Oh, no. Where are we? Let me just see. Where are we? No, no, let's go back to the app service. Apologies. Let's go back to the app service.

[Speaker B]   38:04
Or this one?
Oh, this is the resource group. This is the oh, where is the app service? What did I do?

[Speaker A]   38:11
Yeah, it's some somehow we went back to the yeah, here we are. OK, we in the web app now, so just type in defender there now.
Yeah, I I doubt if it'll be on the Defender for Cloud, but maybe it is.
No, wait a second. This one does look like it's on.
OK. So it is on, right. And you can see it actually tells us some of the things that we just talked about, right. Managed identity should be turned on diagnostic. Yeah, diagnostic. OK. And then actually that was.

[Speaker B]   38:42
Oh, it should be enabled web application only. Yeah, everything that we just talk about now.

[Speaker A]   38:47
Yeah, and that's actually the next thing I just wanted to quickly go and look at. So let's just get rid of defender there on the left hand side.

[Speaker B]   38:50
Diagnostic block should be enabled. Wow.

[Speaker A]   38:57
Yeah, so let's go look at configuration there on the left hand side, configuration preview.
Yeah, OK, so we can see general settings. OK, always on is turned on, which is good.
Let's go to stack settings there.
Yeah, so that's fine. WordPress, PHP. There's nothing there.
So we was let's go back to general settings.
Yeah, Scroll down. Is that it?

[Speaker B]   39:52
Yeah, that's it.

[Speaker A]   39:52
1.2.
Just click leave preview there for a bit where it says on top. Yeah, click that. Yeah, just say that.

[Speaker B]   40:05
Where is it going?
Oh, also there's another. Oh, OK.

[Speaker A]   40:19
This is the this is the old one. Well, yeah, just Scroll down there.

[Speaker B]   40:21
Hmm.
Tell me to stop now.

[Speaker A]   40:25
HTTP version 1.1 always on is on, which is good. HT the HTTPS only would normally recommend to to put that on, right? So it's surprising I didn't see that, you know? Yeah, yeah, yeah. So I I don't. Yeah, you know, so so that that is a setting we'd normally have.

[Speaker B]   40:35
Yeah, it's supposed to be on. Yeah, 'cause we don't want HTTP.

[Speaker A]   40:44
There's normally another setting for 64, but but I don't think we need that here. Let us scroll up PHP 8.2. That's fine. OK, yeah, I guess it already sets it to 64, but maybe. Or maybe it's not really required here.

[Speaker B]   40:58
Yeah.

[Speaker A]   41:03
Um, OK, let me just check what else we can quickly as I said today, just.

[Speaker B]   41:07
What is this? Uh, 2.0 proxy? No, we don't want that. OK, that's a proxy. But yeah, this is supposed to be on, definitely.

[Speaker A]   41:16
OK, so there's just a couple of other things I'll have a look at here. So if we go there to access control IAM, just show me what's in there.
OK, and let's just click View access to this resource.

[Speaker B]   41:33
Which one is that or this one?

[Speaker A]   41:34
In the like right in the middle, yeah.

[Speaker B]   41:43
Oh, OK, so this this is they didn't put the group, they just put all the administrators, OK.

[Speaker A]   41:48
Yeah. So you've got like, I don't know who those other two things are. Zava, Zava. All right. And then you've got.

[Speaker B]   41:55
It's probably some, yeah, always inherited, OK.

[Speaker A]   41:59
Yeah. And then, OK, let's go down. So you got a bunch of people with reader access, which is OK. Billing reader is also OK. Cost management is also fine. Let's just go down.
OK, so you've got some Microsoft people with access, reader access, [Name Redacted], [Name Redacted], and [Name Redacted], [Name Redacted], right? You've got some user.

[Speaker B]   42:20
Yeah, oh yeah, of course they were, they were doing the set up or they it's inherited. So that means they they are still owing, owning the the whole, uh, Azus tech here or from the network side.

[Speaker A]   42:25
Yeah.
Correct. Yeah. OK. All right. So this is not, this is not this beta that sees other customers, right? It also, well, I mean, yeah. So I mean, if you look at it like the Microsoft people for starters, they've only got reader access, right? Which is a good thing, right? And if I go up, I actually don't see anybody with contributor access, right?

[Speaker B]   42:35
Oh really?
Hmm.

[Speaker A]   42:48
Yeah, just got a little bit up there. All right. So, so the only obvious other concern it's it's not a big concern. I mean you you you've got a you've got a set of owners which is you know which is inherited which is which which today counts as one to like 4 people. I don't know what those Zava ones are.

[Speaker B]   42:59
Hmm.
Yeah.

[Speaker A]   43:07
Right. You know, so, but yeah, sometimes I see in some customer environment there's a lot of owners and there's a lot of contributors, right. And obviously what that means is that those people can do a lot of stuff in your environment, right, which is a bit of a risk, right, if you have too many people, so.

[Speaker B]   43:22
Yeah.

[Speaker A]   43:24
Uh, it just so.
Uh, let's just see from uh.
I don't think let's go back to configuration. I I don't think it applies for PHP, but I just want to double check that. Just go to configuration setting there to do with debugging.
It normally should be turned off.
Uh, platform SC ICSCM per basic or or see that's something we like to turn the that actually off. Alright, SCM basic author, right? We like to turn that off. Uh, but let's just see SSH on always on session affinity.

[Speaker B]   44:01
Mhm.

[Speaker A]   44:05
Is there anything there to do with debugging? I don't see anything to do with debugging incoming, OK.

[Speaker B]   44:12
When when debugging be on the rock site?

[Speaker A]   44:16
No, it's normally here, but maybe with PHP, maybe it's not an option. All right. Right. Yeah. So yeah, you see, it's the only other thing, you know, which we can potentially investigate, but I don't think it will work, right.

[Speaker B]   44:20
Hmm.
Oh, OK, 'cause we are on the web.

[Speaker A]   44:33
Is he clicked on path mappings?
I don't think it will work, right? Yeah, I know this is OK. This is to do it mounting storage, right? Yeah. So that that that workaround you guys did, you know, for the different websites because you know, yeah, with the slash thing, I think you probably had to end up doing that, right?

[Speaker B]   44:52
Hmm.

[Speaker A]   44:53
So that is fine. Let's just quickly now the part that I'm a little bit confused about, right, is what exactly is your your firewall and are you using? There's a little bit of confusion about what's going on here.
Because it seems like there's a bit of both, right? So let's just go there on top and type in App Gateway.

[Speaker B]   45:16
Kay, while we here on the WordPress, are we able so we don't have the logs for WordPress itself?

[Speaker A]   45:24
No, those will go elsewhere. Well, it depends, right? So, well, it depends, right. So if if you go down to that same setting we had a little bit earlier, right. So if you Scroll down to where we were earlier in the diagnostic settings.

[Speaker B]   45:28
OK, OK.

[Speaker A]   45:39
Right, so it depends on how WordPress works, right? So yeah, Scroll down.
Yeah, you'll see. So, so I mean, yeah, So what happens here under diagnostic settings? See, those are the logs you see. So there's the HTTP logs and whatever else, right? So depending what WordPress does, but what you can look to do right is if you go there to App Service logs.

[Speaker B]   45:55
Oh, HTP logs. OK, OK.

[Speaker A]   46:03
All right. Yeah. Just on the left hand side, on the left hand side, then I'll go on the left hand side, just below, just below diagnostics. Yeah, yeah, right. Now if you look here.

[Speaker B]   46:06
OK.
Oh, yeah, OK, yeah.

[Speaker A]   46:17
Right, you'll see. OK, right now it is file. OK, so if you actually want to see the logs, right, so this is where you just configure it. Now they always like to move this stuff around just to confuse me. Just type in log there on top where you're saying search.
In fact, let's do this quickly for your SCM website. Let's go and look this at your SCM website. I'll be interested to see what it shows. All right, so let's go to your SCM website. Yeah, yeah, so go in Azure. Yeah, in Azure to your.

[Speaker B]   46:43
The same thing. The same thing, OK.

[Speaker A]   46:51
To your SCM website. Yeah, yeah, go there. Yeah. OK, then type in, type in. OK, so there's the on the side. No, no. So first go back into Azure. Let's go back into Azure.

[Speaker B]   46:52
Oh, you mean to to the way FCM? Uh, OK.

[Speaker A]   47:03
Yeah, they. Yeah, click there, right? And click there on log stream on the left hand side. Click on log stream.

[Speaker B]   47:06
Wait.

[Speaker A]   47:12
You see, normally you'd configure this information to also go into now. Yeah, you'd also yeah, and I normally you can see this log screen, but it's only stored on the file system. If you configure the diagnostic settings, then it'll ensure that the information ends up going to Log Analytics so you can view it a little bit later.

[Speaker B]   47:16
Going to the log stream OK.
Yeah.
Yeah, that's good. We need that. Yeah. Because for for a public website, you need to have your logs, yeah.

[Speaker A]   47:32
All right, so.
Yeah.
Yeah, so, so right now I'm not seeing anything there, all right. It's going to refresh the other websites. It's not really anything coming through. So, so this would indicate that it's potentially a WordPress issue that is not coming through through the normal logs, all right.

[Speaker B]   47:56
Oh, through the normal logs. Yeah, yeah, it's not.

[Speaker A]   47:58
Yeah. So normally sometimes like the other customers working with, you know, they had a node based application and whatever errors was coming from node, we could see it here and that would help us with troubleshooting, right. Just the way it says log level, let me just see what it just click that.

[Speaker B]   48:09
Hmm.

[Speaker A]   48:16
Yeah, log level. OK, it is already on verbose. Yeah, there's nothing coming through. So I I don't know why your SCM website's not working. You will probably have to go into the insides of WordPress. Have you guys tried to log into WordPress here and see what's happening?

[Speaker B]   48:18
They're both there.
Yeah, yeah, I went to the logs. Oh, actually, I haven't seen what the logs are saying at the moment. So it could, yeah, the last time I work on this was was quite big actually. In terms of what the logs are saying, I can't remember now. I'll lie.

[Speaker A]   48:51
Just check something here. Where is it? WordPress Azure.
We use the website.
Oh.
So one of the things you could potentially, I mean I.

[Speaker B]   49:04
Oh, so, so, so I went in through the what do you call that?
What do you use that thing to go in?
That's one thing that you used to go in Yemen. Is it on deployment? No. What do you call those things that you used to go in? Yeah, yeah, I went in through the SSH and then it create a command line.

[Speaker A]   49:20
Uh.
The.

[Speaker B]   49:32
And then you you you are into the WordPress.

[Speaker A]   49:37
Yeah, so, yeah, so.

[Speaker B]   49:39
So this is where you can see the locks now.
Oh.
Oh.

[Speaker A]   49:48
Oh, OK, you SSHed in to go into the logs here and were you able to find anything?

[Speaker B]   49:51
Yeah, yeah, yeah. Like I said, I've been looked at it in a long time. So let me, let me, let me see quickly. I know you need to go.

[Speaker A]   49:55
Yeah, so, so yeah, so let me just show. So let me just show you some stuff here. This is not so. So this website here is a useful website. All right. I don't know if I shared it with you earlier. All right. It's a GitHub website. All right. So you'll see it actually tells you.

[Speaker B]   50:03
Mhm.
Oh.
8.4 Yes, yeah.

[Speaker A]   50:22
What is supported and what is? So we've got to double check which one yours was pointing to, right? And here's some of the stuff I was talking about, right? You know, for us to go and enable managed identity on this stuff, all right? And then further down here, all right, for you guys in terms of what you're doing, how to enable debug logs for WordPress and App Service.

[Speaker B]   50:26
82.
Hmm.
Oh, OK.

[Speaker A]   50:42
All right, so here it tells you exactly what you need to do. Add the following code into this. All right, you need to put this here, all right? And then it all. Yeah, exactly right. So for your troubleshooting the other purposes you can do here.

[Speaker B]   50:42
Oh, OK.
And then you can see the logs there, yeah.

[Speaker A]   50:58
Here's also enabling CICD for WordPress. You know, for on app servers that you we potentially can look at a little bit later, right another day, but the stuff I wanted to see here.

[Speaker B]   51:04
Hmm.

[Speaker A]   51:10
Yeah, you know, you can connect to the database, you know, PHP, my, yeah, my admin, right. You know, so this year is also something you you potentially would be useful for troubleshooting purposes as well, you know, as well. So, so yeah, so this website's got some really good stuff.

[Speaker B]   51:14
Yeah, PHP. Yes, yes. Mhm. Yeah. Oh.
Yeah, definitely, definitely.

[Speaker A]   51:27
In terms of, yeah, I'll put it in the chat window. Yeah, yeah.

[Speaker B]   51:28
Put it, put it for me there on the chat and then I can, I can, I can summar bookmark it for you because it's definitely better. It's definitely got some stuff that I can look at in the meantime.

[Speaker A]   51:37
Yeah, right. So, yeah.
Yeah, you can see there's hosting plans, et cetera, et cetera, a whole bunch of little things, you know, that can be useful for performance optimization, scaling, et cetera, right?

[Speaker B]   51:43
Oh.
It it takes a lot of information for me, by the way, information overload. So yeah, yeah, yeah, yeah.

[Speaker A]   51:51
Yeah, you don't need to use all of it, right? I mean just use the stuff that you need to use, right? But have you logged into the actual? You see yours, this is the other one. Maybe this is what you need. Enable multi site WordPress and Azure App Service.

[Speaker B]   52:09
Yeah, that that that's what we were battling with. We were not able to enable it for whatever reason.

[Speaker A]   52:15
Oh, OK, maybe you needed this. You do need a maybe a custom.

[Speaker B]   52:18
Hmm.
No, we had the domain. So the question was how do we put subdomain? We we better a bit with that one.

[Speaker A]   52:27
OK. All right. I've, I've, I've got a, yeah.

[Speaker B]   52:28
So maybe that's something that you can maybe you you can tell us what your other customers are set up, if they manage to get it right or not.

[Speaker A]   52:35
Yeah, I I've gotta find out a little bit more. I'll speak to [Speaker C] about that in terms of what it did, but have you logged into the WordPress portal and and if like has it shown you anything in there?

[Speaker B]   52:39
Oh.
Like I said, I haven't tried to troubleshoot in it. Oh yeah, so I couldn't get into the log press WordPress portal or because it's for some reason my password, it's got messed up. So actually that's our biggest problem, our password.

[Speaker A]   52:47
Like.

[Speaker B]   53:06
Got messed up. I don't know if there was an update that came through or what. I actually wanted to check this thing to see how do I reset my own admin for WordPress.

[Speaker A]   53:26
Yeah, so I mean on on the same website I gave you, it talks about changing the WordPress admin credentials, right? But it does say, yeah, so so you'll see it's in the app settings, right? So just share your screen. I mean, technically you should be.

[Speaker B]   53:31
I can see that, yeah.
Non persistent.
Yeah.

[Speaker A]   53:43
Using what you see in the app settings right now, I don't know if they got modified somewhere along the way, right? So if you go into, well, yeah, any one of these, obviously every one of them has a different set of settings, but if you click the environment variables.
Click on environment variables, right? And if you click show all values.

[Speaker B]   54:04
Yeah, actually I was looking for this. Where is the admin one that I'm supposed to be using?

[Speaker A]   54:09
So it's sometimes that's a good one. Set a PHPMI admin.
To the settings and.
I passed on to.

[Speaker B]   54:22
Yeah, because yeah, I couldn't find it here. I can see the database, but I couldn't see anything to do with WordPress or PHP.

[Speaker A]   54:31
Unless it's the same as the database. OK, let let me see if I can find out about that. Uh.
WordPress credentials. I last worked this a while to change WordPress admin credentials or WordPress hosted. It doesn't have much here. To change you need to log into the admin dashboard and change it from there.

[Speaker B]   55:02
How do you? How do I? What is the the the admin dashboard password you see?

[Speaker A]   55:06
Yeah, I get. I get what you're saying.

[Speaker B]   55:10
So actually that admin. Oh OK, by the way, so you go to admin and then in there you've got various usernames. So at least I'm supposed to have one sort of overriding username that I should be able to to control, you know?
But at the moment it doesn't look like that.

[Speaker A]   55:31
Yeah, OK, let let me do some homework on that and see.

[Speaker B]   55:35
Yeah, because that's that's my that was my biggest issue to see. OK, because now at the moment we can't. If I go, OK, this one is West. But even if I go to where is the Zava quarter one, this one was one that I was using.
Sure you.

[Speaker A]   56:00
I remember I did log in, but I did it a long, long time ago, so I just need to remember.

[Speaker B]   56:01
OK.
Yeah.
Hey you see you come to you come to WP login.

[Speaker A]   56:07
What it was?

[Speaker B]   56:14
Oh, actually this is the problem. This is where the problem started. For some reason it's not loading the WP thing logging admin page. That is our biggest issue.
So somehow I dononet know if iTunes the plugin that messed it up or what.

[Speaker A]   56:35
OK, I'll need to check up for you on that. Uh.

[Speaker B]   56:37
Yeah, please check it up in terms of how we can, because it's it's really frustrating because it seems like I've got the back end, but I can't control, you know, I can't go inside the back end to check everything to make sure things are fine.

[Speaker A]   56:54
Want to between you and looking to my.
Loading enabling managed identity, configure managed identity.

[Speaker B]   57:09
Yeah, maybe if we can get managed identity, maybe that can give us that access as well. Actually we need to do that because if we can have, if we can use, if we can use managed identity inside what were inside the admin part as well. Actually that would be first price now.

[Speaker A]   57:09
OK.
Yeah, it might. It might. Yeah. So. But yeah, we.
There's a database name.

[Speaker B]   57:29
Because most of the people who go in to do updates are internal, so we should be able to link them to their intra IDs. Then we don't have to rely on a different username password sitting somewhere.

[Speaker A]   57:46
Yes, that's correct. Yeah. OK. So, yeah, yeah. So [Speaker B], I've got to jump for another meeting. Yeah, I'll send you a note. You can just or just send me a note about what your availability is like and then we can try and schedule. So we we actually covered quite a bit. I've got quite a bit of insight.

[Speaker B]   57:48
Yeah, yeah. So that that would be a good improvement from outside as well.
I know, I know, I know. Yeah.

[Speaker A]   58:06
Already in terms of just this hour or so that we spend with each other and we're gonna just have a few more calls just to look at a few more things, right? We already covered quite a bit, right? So I already have quite a bit that I can start reporting on, but just send me a note of what your availability is like for the remainder of the week and I'll try and.

[Speaker B]   58:12
Yeah.
Yeah.
Yeah.
Oh yes, we were saying we'll talk on the week. Um, what? What's your availability after 2?

[Speaker A]   58:28
See where?
Yeah.
It.
Oh, today I've got like a funny day, so uh.

[Speaker B]   58:36
No, I mean Thursday and Friday because my afternoon seems to be, yeah.

[Speaker A]   58:38
Oh, Thursday, Friday. Yeah, yeah, yeah, that that should be fine. So Thursday somebody, you know, somebody told me I got a meeting tomorrow at 2:00, but they didn't put it in my calendar, right? Just send me an e-mail with your availability and I'll respond, right? I'll just need to double check with some other requests, but I think I should be able to make tomorrow after 2.

[Speaker B]   58:48
Yeah, yeah.
OK, I'll do that. I'll send it. I'll send it to you, yeah.

[Speaker A]   58:57
Right. Probably around. Yeah. Yeah, I think. I think tomorrow after two I should be able to. Maybe around 3:00 I should be able to. Yeah. Cool. Thanks, [Speaker B]. Have a good day.

[Speaker B]   59:03
OK. Thanks a lot, [Speaker A]. As you see, you see, it's not so tough. I just need you to come in here and hold my hand. That's all. Yeah. But thank you so much. All right. You too. Cheers, mate.

[Speaker A]   59:08
It.
OK, keep well. OK. Thank you.

[Speaker B]   59:15
Yeah.

[Speaker A] stopped transcription
