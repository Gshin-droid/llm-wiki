---
title: "\"Anthropic Engineers Reveal How to Build AI Agents with Claude Opus 5.5\""
source: "https://www.youtube.com/watch?v=YL-vgQepS2I"
author:
  - "[[Dev Docs Explained]]"
published: 2026-10-15
created: 2026-12-08
description: "Anthropic engineers are sharing how modern AI agents are built — and why Claude Opus 5.5 changes the way developers approach agentic systems.From agent architecture and context management to memory"
tags:
  - "clippings"
url: "\"https://www.youtube.com/watch?v=YL-vgQepS2I\""
fetched: " 2026-12-08T15:43:09+05:00"
---
![](https://www.youtube.com/watch?v=YL-vgQepS2I)

Anthropic engineers are sharing how modern AI agents are built — and why Claude Opus 5.5 changes the way developers approach agentic systems.  
  
From agent architecture and context management to memory graphs, autonomous loops, orchestration and reverse engineering, this technical session explores what it takes to build more capable AI agents.  
  
Topics covered:  
\- Claude Managed Agents and agent architecture  
\- Building an Opus 5.5-powered agent  
\- Skills, loops and memory systems  
\- Context resets and agent harness design  
\- Agent dreaming and orchestration  
\- Reverse engineering with Claude agents  
  
Referenced session timestamps:  
00:00 — Introduction to Claude Managed Agents  
07:45 — Opus 5.5 architecture  
23:40 — Skills, loops and memory graphs  
54:00 — Agent dreaming and orchestration  
1:10:23 — Reverse engineering  
  
Subscribe to Next Gen Breakthroughs for AI engineering, automation, developer tools and emerging technology.  
  
#ClaudeOpus55 #Anthropic #AIAgents #AgenticAI #ClaudeCode

## Transcript

**0:00** · Let's get going. Um, so I'll start with the basics. So, we'll we'll we'll start with what What is an agent or what makes an agent work?

**0:08** · Um, so agent is basically uh a model in a loop with tools. So, you'll see on the left you have the model that's deciding and taking the next action and calling tools in a loop until your task is done. So, that's like the very basic what what an agent is.

**0:27** · Yep.

**0:38** · Uh, a link to the slide deck? Um, we can try to We We We can We can share it after.

**0:45** · Yeah, we'll we'll share it after. It'll be hard for us to get it out right now. Um, but happy to answer questions uh and and share the slide deck at the end. Are you Is it hard for you to see see the slides from the back?

**0:56** · Okay. Sorry about that.

**0:58** · Um, all right. Uh, the next thing I wanted to chat about is what a harness is. Harness is typically like a layer that wraps around the model that helps you make these tool calls in a loop to get you the outcome for the task that you're the task at hand. And it's making assumptions about what the model cannot do and trying to sort of fill those gaps. So, it's running in a loop, making tool calls, managing your context, encapsulating everything that the model cannot do. A good example is our Sonnet 4.5 model had something what we called uh context anxiety.

**1:30** · So, whenever Sonnet 4.5 felt like you were getting to the end of the context limit, it would try to wrap up the task really quickly. So, when you're building a harness around Sonnet 4.5, you would add something like a context reset to get around the limitation of the anxiety. But with the next model like Opus 4.5, Opus 4.5 did not have this limitation and you did not need to do this like context reset for Opus 4.5.

**1:54** · So, when you're building a harness, you want to encapsulate all these assumptions for different models and keep up with it with every new model that comes up, which is why building a good harness is really, really important, and that's something we've tried to do with Cloud Managed Agents.

**2:11** · And then the last bit, uh you want your agent to have access to a sandbox or a computer, essentially uh the a place where it's going to run the code it's writing to execute the task. Um so, typically you're giving Cloud access to like a sandbox or a container where it's executing the code it's writing. It's able to edit files, install dependencies, etc. Cloud Code is a really good example of this. It's running It's a harness essentially running locally on your computer, has access to your files, and it's executing updating your files as it goes.

**2:39** · Um it's also writing uh code that's untrusted. It might be buggy, so you want to make sure when you're deploying production agents, uh your the code your agents are writing is sandboxed and contained within a container.

**2:53** · Um and then you want your sandbox to be isolated and the blast radius to be limited. So, typically you want to execute every task in a separate container, so you're not mixing up and you're not um uh increasing the blast radius for for your tasks.

**3:08** · Next up, I'll walk you through um the first architecture that we actually built Managed Agents with. This was in December of last year where we shipped our first architecture to our early access customers, got a bunch of feedback, and then actually pivoted to a new architecture. So, I'm going to walk you through some of like the pitfall pit falls and like issues that we saw with the first one.

**3:29** · So, with the first architecture, what we did was we put everything in the container. So, we had the session log of everything that's happened within that session. So, that session is essentially your um unit of work. Um the harness was also running inside the container, and then the sandbox execution was also happening inside the container. The benefit of that was like because everything was in the container, there was no service boundaries to design for.

**3:54** · Everything was local, um easy to edit. File edits were essentially just like sys calls.

**4:02** · But, what happened was we realized we adopted a pet. Um so, if uh if you've not heard about the pet and cattle analogy from like the old infrastructure days, um pet is when you essentially have a named and hand-tended entity. When it gets sick, you have to nurture it back to life. Otherwise, you you basically cannot afford to lose it. And cattle is more interchangeable, more disposable.

**4:26** · So, when one fails, you can replace it with another one and move on. So, a good example is imagine you had like a single database shard. It goes down, your product is down, you have a pet. But, imagine you have a master replica set up. Your master goes down, you can bring up a replica. That's a cattle, right?

**4:41** · So, you have many instances, one goes down, that's not a problem, you can bring it back up. So, what we had with our initial setup was essentially a pet. Um so, few few issues with this. Debugging was really hard because everything was running in the container.

**4:56** · We didn't know what was causing the issues. So, a a dropped packet, a dead container would show up very similarly, and we had to essentially like web socket stream into the container to debug. Um the other issue was investigating meant we had to uh essentially investigating was hard because customer data would live on these containers. So, we didn't have a way in essentially to go in and debug.

**5:19** · So, that was like the other issue we saw in our early access. And then the last one was if a customer wanted us to connect to, let's say, an MCP in their VPC, it meant peering networks or shipping them our harness and having them run it. So, there were like a bunch of challenges with that architecture that that we weren't able to really have a good solution to overcome.

**5:39** · So, what we decided that we wanted essentially decouple the brains from the hands, and I'll dive into what that means. Um so the agent essentially became three separate interfaces. On the left you have the session, which is essentially an append-only log of everything that has happened in the session so far.

**5:59** · In the middle you have the brain, that's your harness or the agent loop along with Claude. Um and then on the right are the hands. So sandboxes, your MCP tool calls, etc. Provisioned on demand, uh gone when the work is done. And if you need if you lose a sandbox, you just spin it back up.

**6:17** · So every component essentially became a cattle and interchangeable. So when the sandbox died, uh the harness or Claude could choose to just spin it back up, right? The error essentially went back to Claude and the sandbox to Claude was essentially like any other tool call. So the tool call failed, sandbox fails, it decides what to do, and it might decide to spin it up again or choose to continue to move on.

**6:38** · Um when the harness died, you could bring up a new instance of the harness and continue where you left off by essentially just reading your event log from the session and continue from there. So work resumes from the last event as if nothing went wrong. Nothing happened. Um so the only thing we're protecting here was like your session log. Everything else was interchangeable, could go down, you could bring it back up.

**7:02** · The other thing what we did was credentials never entered our sandbox. With our previous setup, your credential would be in your sandbox, so you'd be more susceptible to prompt injection.

**7:12** · The change we made was if the sandbox ever needed to call out um to uh something that needed a token or access control, it would be routed through a proxy that would inject your token before it called the external endpoint or external MCP. That way the model never sees your credentials or your tokens, which means you can never prompt inject Claude to say like "Hey, give me your tokens." or print out the tokens or write them to a file. You can never do that because Claude actually never sees your your tokens.

**7:45** · The other thing we did was because we had this like append-only event log in the session, um our compaction strategy could stay flexible. So, nothing is ever thrown away. We're not compacting and changing your event stream. We're always storing each and every event that happened, and then the compaction strategy is the one that's deciding, "Oh, do I want to look at my entire event log, uh summarize it and put it in the context? Do I want to only look at like the last N events and put those into context?" So, we we could have a more flexible context strategy because of this like interface design that we chose.

**8:19** · And then the other benefit we saw is because we could immediately start our inference calls, we were able to bring down the time to first token by about 90%. So, the Cloud would only spawn the sandbox when it needed, and it would not wait for the container sandbox to spin up for you to get your first token back. So, we were able to get like a much snappier and faster experience with this uh architectural change.

**8:44** · Um and then here here's sort of like the illustration of like one brain can reach many hands. So, uh your agent loop or harness can now call a sandbox container, it could call into a customer's VPC, it could call into an MCP server. So, all these like hands are essentially interchangeable, and you can call and plug in many of these, and it made our architecture a lot more flexible.

**9:07** · Um so, if you take one thing home from this, it's that harnesses encode assumptions, and assumptions can go stale. So, we designed interfaces to outlast these assumptions and made the architecture more flexible. So, this allowed us, like I said, change our compaction strategy, change out the harness completely, but the interface and the architecture remains uh the same, and we can really have a more pluggable way of operating this.

**9:37** · All right. So, next we're going to get into a little bit of a hands-on portion. Um we got you some complimentary API credits to help you build with us today. So, please scan the QR code, either sign in to your Cloud Platform account or create a new one and you should be able to um get in there and get those credits so that you can build with me and and then with Gabe.

**10:02** · And I'll I'll I'll leave this for a for a second. Hi.

**10:07** · Sorry, what?

**10:09** · Last slide?

**10:19** · It's basically what we talked about here, right? This is the This is sort of like the three interfaces we design for, right? So, the first one is the The The question was like, what were the interfaces that we designed that may may make things outlast uh changes. So, we have the append-only session log, you have the harness that's again interchangeable, and then the hands where you can plug in a sandbox, tool calls, or whatever the model might need access to and that that's what kind of makes it more generic and extendable.

**10:50** · All right, going back to the credits. Uh does anyone else need to scan this before we jump in? Okay, still seeing a couple phones. Going to give everyone about 30 seconds. Thanks for your patience. Oh, there are problems with the internet. Oh, no. Uh Gabe, do we have a mic cuz I can't hear some of the questions. Yeah, the the the credits should arrive once you once you sign up in a hopefully a minute or two.

**11:37** · Um yeah, we're getting a mic so that we can hopefully walk around and get get some of these questions. But yeah, I'm going to walk you through building a really simple agent that tells you jokes.

**11:51** · Uh and I'm going to cover some of our core APIs or concepts first and then we'll hop over to platform.anthropic.com to build your first agent. Um so our first step is going to be creating our our environments API, which is V1 environments that helps you create the environment or template for your sandbox. So this is going to have uh your networking setup, so do you want uh unrestricted networking or you want to restrict it to specific domains or MCPs? You can define what packages you want installed on your uh container or sandbox.

**12:24** · Um so this is going to be like the first step we're going to take to set up our environment. Next, you're going to create the agent.

**12:31** · So agent is essentially uh um you you can give your agent a name. So in this case we have we're going to call it joke teller. Um we're going to choose which model you want to use for this agent. You can use Opus 4A, you can use Haiku uh or Sonnet, uh your your choice.

**12:48** · Uh and then we're going to provide the agent with a system prompt. In this case we're going to say you're a comedian, find a fresh joke on the topic, deliver it well.

**12:57** · Uh and then you can provide this agent with tools. In this case we're going to provide it with agent tool set, which is sort of like our basic tool set. This is like your bash tool set, read, write, grep, etc. And you you almost all agents will need need this. Um so that's going to be your step two. Step three is going to be finally creating the session.

**13:17** · Um so session takes an agent ID and environment ID and creates a session. This is your task unit of work or your task. Um and when the session is provisioned, it's idle. No work has been done, right? Until you send an event. And then this is sort of what an event stream on your session would look like.

**13:38** · Um, you're going to have events that you send and then events that the agent will come back to you with.

**13:42** · On the left side you'll see you have user.message. You can say, "Oh, tell me a joke about distributed systems." And then the agent will come back to you with a funny joke. Um, you can use something called a custom tool. Custom tool essentially lets you define a custom tool that you want to handle, how you uh how you respond to it. And Claude will essentially put a custom tool use event on your event stream that you can listen to. And then you can process that event and then return the result um to Claude as custom tool result. And then there are some other examples in there for what type of events you would see.

**14:13** · So, you'll see session.error if your session ever ends up in an error or sees an error. Status idle is when your session is idle, not working. And this is typically when you're not really have a sandbox that you're using. Um, and then interrupt on the left you want to stop or kill the session and don't want to do the work anymore.

**14:31** · Uh this is sort of like our full feature list. Maybe if we have time at the end Gabe can kind of come back to this and dive in, but Gabe will be kind of working with you on his part of the workshop going deeper into some of like these concepts like multi-agent and memory that we also provide.

**14:46** · Oh.

**14:47** · All right, before we go to that one, we're going to hop over now to platform.claude.com. Um, and hopefully you can use your API credits and see those now. If you don't, have Travis walking around with a mic in case you have questions or need to just like flag him down for for anything. Um, but if you go to your console, you'll see in this manage agent section there is something called as a quick start.

**15:12** · This is sort of like our um all right, thank you. Um, so it sounds like maybe everyone might not be able to follow along, but hopefully um we can find a way to share out these slides and you can try it out at home. Or if you have your phone, maybe you can try to pair it with your hotspot and see if you can follow along. Um all right, so let let's try this one more time. We're going to say, "Build me an agent that tells me jokes every time given a topic."

**15:43** · And then you just hit enter. And you can see Claude is coming up with a system prompt. It came up with a name, a description, chose a model. You can like go change this model if you want to, and then um give the agent access to the agent tool set. And then you'll hit uh create agent.

**16:06** · That should basically call the V1 agents endpoint to create the agent. Okay, that that got created. Next, we're going to configure the environment, uh which is the template for the sandbox. Uh we're just going to create a new one.

**16:28** · And then we'll just give it unrestricted access for this one, but you can obviously when you're building a production agent, you you want to tighten the access, control which domains it can uh reach out to or specific MCP servers. So, we'll do unrestricted. And then here you can see you can like choose packages you want to install, um etc. And then next, we'll just go and start the session.

**16:54** · All right. Now, we're going to go test run our session. Uh right, tell me jokes about cats. And you'll see the model started thinking. And it came up with a cat joke.

**17:15** · Yeah, that that was like a that that's how easy it is for you to go build your agent. Now this agent is up and running in the cloud. All you have to do is start a session with the agent, send events, get back events. Everything else is managed by us. So we're managing all the infrastructure, the hosting, the harness, the sandbox management, the scaling, the storage of your event log, and then you can focus on building your product around this.

**17:39** · Um thank you. I'll now hand it over to Gabe to do the more hands-on bit of the workshop and hopefully hopefully we have better what luck with our Wi-Fi.

**17:49** · Thank you.

**17:52** · \[applause\] Can you hear me? Great. I see there's a bunch of people that are kind of squished in the back. There's room here and here if you want to come in uh so we can fit everybody in. Um before we start, here's a repo that we're going to be using. Um so if you want to take a picture of the QR code, get clone that repo, um CD into the research desk directory, and then run npm install or bun i.

**18:23** · Um I'll let you do that and then I'll walk you through through what we're going to be building today uh together. Um still see some phones out. I know you're there's Wi-Fi issues. Hopefully you can you can get uh you can get to the repo. Um Okay, oh oh I see. Okay.

**18:43** · \[laughter\] Cool.

**18:49** · All right.

**18:50** · So what are we what are we going to be building today? We're I'm going to show you how you can use uh cloud managed agents to build a variety of different applications. We're going to start with uh building a custom chat-like interface so that you can talk to an agent. We can say hello. Um then we're going to augment that agent into a multi-agent uh ecosystem so that it can delegate tasks uh to sub agents. We're going to give it skills, uh specifically a skill to be able to call the SEC website and get SEC filings for individual tickers and analyze specific forms.

**19:23** · Then we're going to be able to use the these new enhanced agents to run more asynchronous agentic tasks that can take a long time to run.

**19:34** · And then we're going to bring it all together by enabling the sort of map reduce interface where we can talk to an agent and that agent can then delegate to many agents and do sort of like a map reduce thing showing you how you can build a custom harness on top of CMA to orchestrate, you know, your own work with custom tools and manage multi-session kind of interactions.

**19:58** · And then we'll finish up by I'll show you our deployments API that allows you to set up recurring work on a schedule so that you can run sessions on a on a given cadence to run kind of longer term analysis that keeps updating itself.

**20:13** · Sound good?

**20:16** · Quiet. Okay, great.

**20:18** · All right, so let's switch over to a coding interface. I'm going to be using Cloud Code for this. You're free to use whatever coding agent you prefer. I don't think anybody's writing code by hand so I'm not going to do that either. There is a skill that we've loaded up in your repository that's going to walk you through the workshop step by step.

**20:41** · So if you want to rerun the workshop after I'm done later on when you have better Wi-Fi and better internet access, you're able to do so at home. So the first thing you want to want to do is I assume you've checked out the repository. You've CD into the research desk repo. You've run bun I. We're going to spin up our server with bun run dev. I'm going to make this bigger. I'm assuming nobody can see.

**21:06** · Okay, is that better?

**21:09** · Yeah?

**21:09** · And then if you have questions while Gabe Gabe is presenting, feel free to raise your hand and I can run to you with the mic.

**21:15** · We we have helpers, so if you run into issues, raise your hand. People will come um help you help you out. Um cool. So if you've gone this far, you'll be basically be able to load this website. Uh and the first thing you're going to want to do is go to the setup page.

**21:31** · Um Everybody with me so far?

**21:34** · Yeah? Okay.

**21:36** · Um now we're going to Um Okay, once the once the he takes a picture, we're we're going to start up our workshop skill. So in Cloud Code, you can type in workshop start. Uh and it's going to start running through the workshop for you. We're going to do it in six acts. I apologize there's no intermission in between. Um I hope that's okay with y'all.

**22:03** · Um but we're going to go through it. Uh Cloud will Uh Sure.

**22:10** · We're going to go into auto mode. Um Cloud Cloud is going to keep track of each of the acts so that uh you can continue on. You can keep typing workshop next so that it, you know, is going to keep uh progressing through the through the thing. Uh I'm going to ask Cloud to do it for me but handhold handhold me and teach me what it's doing. Um and so the first thing it's going to basically make sure that our prerequisites are set. Um it's going to copy the dot env.example file into a dot env.local.

**22:41** · Um Oh, no, stop. We're not there yet. Okay. It's a little eager. Okay, it's going to copy that file that file um has a few values for you to fill in. You're going to want to paste in your API key. Um you're going to want to paste in the SEC wants to know who you are when you're calling their API. So you're going to have to put in your name and email.

**23:00** · Um this is just so that they know who's calling them. And then that's basically it. Once um once you've done all that, it's going to Well, we're going to move on to then to the next thing. So, everybody with me so far? You've put in your API key into your .env.local. You put in your Edgar identifier.

**23:23** · Show of hands.

**23:24** · Be a quick show of hands of how how many of you are able to follow along who might have Wi-Fi or Okay, okay. Well, at least one person at least. So, I have MVP. Pardon?

**23:38** · Uh oh oh, for the repo.

**23:41** · This one?

**23:45** · Uh Rowan, you want to hand them the mic?

**23:48** · Yeah, thank you.

**23:48** · Yeah, the slide with the credential.

**23:50** · That's it. The set This one?

**23:51** · Thank you.

**23:52** · Okay, sure.

**23:52** · And then And then given given people don't have Wi-Fi, please please like stop us and ask questions so we can at least make this more interactive and help you understand concepts so they can build with your own time after the workshop.

**24:07** · Okay.

**24:08** · Um I'm Yeah, I have a Yeah, this is the app spinning up when you clone and CD into research desk and run bun run dev, this is the website you will you will get.

**24:24** · Uh can I ask a question?

**24:26** · Yeah, I don't see you, but Oh, we're here.

**24:28** · \[laughter\] Uh I'm wondering like, you know, so when you say cloud handle and manage the agents, where is this running? Is this running on AWS?

**24:37** · Yeah, that's a good question.

**24:38** · So, we we we're going to run it in our own infrastructure. Um today we we have like a one-P offering that we run on, but we also have cloud platform on AWS if you want to run on AWS using your AWS credits. What we also offer, and maybe we can talk about this after this demo, is self-hosted sandboxes. So, if you want to bring your own sandbox through different providers like Vercel or Modal or Daytona or a bunch of others, you can do that. Even, you know, through Google Cloud and and AWS.

**25:08** · If you want to run your sandbox in that environment, you can. Um Okay, I'm going to continue with the demo. The The first thing you want to The next thing you want to do is create push this button, which is going to create your agent. So, it's going to create two things for us. Um an environment, which Priyanka talked about, is a template of what the sandbox is going to look like.

**25:31** · Um for this demo, we're going to give it access to a few websites that it can reach out to, mainly the SEC. We're going to add some Python packages so that it can reach out to to the SEC with, you know, some predefined Python packages. Um it's also going to create an agent. So, it's going to create this very basic agent. Right now, it has no tools. Um it has just a prompt.

**25:58** · Well, it has the basic tools, but there's no skills. There's no sub-agent coordination, nothing like that. Um I'm going to tell Claude to um continue and implement the interface with which we can talk to this agent in our application.

**26:15** · Like Priyanka mentioned, the main way you communicate with a session is through an event stream. So, you listen onto that stream for all the events that the agent is pushing back down to you, and you can use that an endpoint to push events back up. So, really, everything that happens in the communication for these more chat-like applications happens on that stream.

**26:32** · So, we can see here what Claude is doing is it's implementing the section so that when I press enter in my chat box, it's going to send a user.message event with the content that I'm sending to that session. And then, it's going to route the SSC stream back onto my browser from my back end.

**26:53** · So, it's going to listen onto um the events that are coming in the stream connection to our API and then re-stream them directly back onto the front end so that I can render them in a nice way. Um and once Claude has done that, we should be able to go to this desk tab and just say hi to our agent. Um and if everything worked, hopefully, great.

**27:21** · Um so, we can see here now we're we're talking to our agent. If you wanted to build a chat-like application, this is where you would stop. Um which is great, but we want to do more. The whole point of Claude managed agents is that you can do long-running asynchronous tasks um not just for minutes, but hours, days, weeks, and even months.

**27:40** · Um so, let's see what we we have to do next, right?

**27:44** · The next thing that we're going to want to do is um Oh, Claude is very eager today. Um okay. The next thing is we we want to augment our agents, right? We want to give our agent a skill so it can call the SEC. We want to use multi-agent coordination so that um our session can delegate work to sub-agents that are more specialized and capable of doing some tasks.

**28:08** · Um and we want to basically move up the ladder of intelligence. Um so, let's do that um by saying uh workshop next. Um now what Claude is going to do is it's going to implement the provisioning scheme to upgrade our agent so that it uses uh more sub-agents or any sub-agents.

**28:28** · Um is we're going to uh give it a skill, a skill that lets it uh um talk to the SEC. We've described how to use the Python package. We described that it has to use the Edgar identity to call um We've We've described all of that.

**28:44** · And we're going to give it a custom tool uh for later in the workshop. Um that custom tool is what we're going to be able to use to tell our head of research agent to spin off multiple sessions that we will coordinate uh for a a sort of custom harness.

**28:59** · So this is what Claude is doing here. Um it's updating its progress, creating this custom tool called dispatch analysis. We're going to come back to this in a second.

**29:07** · Um we give it a schema. Um it's going to update the the description of the main agent so that it creates a new version of that agent. Uh this new version will have um oh, pager duty. Um uh this new version will have uh a few different sub agents uh that it can delegate work to as well as a reference to itself. So if the main agent ever wants to spin off a copy of itself with the same prompt, it can do that.

**29:35** · Um this is important because uh sometimes you don't necessarily know what sort of tasks your session's going to want to do, but you have a general uh idea that you want to have sub agents that you know, spin up and do work. Uh so you can define a self-reference to, you know, yourself that Claude can then spin up a sub agent for.

**29:57** · Um important I this question has come up in the past. It doesn't copy the transcript of that session into the sub agent. It just copies over the tool description and the schemas uh and the prompt uh into into that sub agent. Um cool. So now if we go into here, we should see that there's a new agent.

**30:21** · Oh, I think I need to provision them. So there should be a button in our setup uh that says staff the desk. When I do that, it's actually going to run Oh. Uh uh okay. I ran this before. Let me delete the skill so that I can recreate it for you. Um I was trying to do the magic uh cook show thing, but that's fine.

**30:42** · Um Okay, so we'll delete the skill. We'll ask Claude to re-provision it.

**30:48** · Um it's going to create all those resources, and then we'll be able to see here all the sub agents, the skill that we created, um a memory store. So, for these sessions, we we we also support um long-running memory store that can be shared across sessions. Uh and we're going to use that so that different sessions can learn about different financial instruments, and they can share that knowledge uh with each other.

**31:10** · And at the end of this workshop, I'll show you how you can use that memory, long-running memory, to keep improving your agents long-term over many, many uh sessions, days, months, years. Um cool. So, we should see here that the agent now, in here, um has the skill that we described. It has sub agents uh with their own prompts and tools and permissions. Uh it has a prompt, and it has a model.

**31:39** · Um And I think we're we're ready to use this new dedicated sub agent to do our first asynchronous long-running task.

**31:49** · So, let's uh tell Claude to move on to the next thing. The next thing that we want to do is um we want to tell Claude, not in a chat-like application, but a more asynchronous thing, "Hey, research this financial instrument and give me a report in a format that I define and I care about." And we're going to use something called outcomes. Outcomes is how we've created self-supervision. So, in an outcome, you tell Claude, "This is your task. This is your rubric to evaluate your task." It's going to go off and do that work.

**32:18** · And then when it thinks it's completed, it's going to ask a sub agent to look at the rubric and the work that it Claude did uh and evaluate, "Did it do it correctly and did it do it to completion?"

**32:30** · Uh if it does, then great. And if it doesn't, it will try again. Um so, here what Claude is implementing for us is basically this user-defined outcome event so that anytime we start a session in our UI that I'll show you for a specific ticker, it's going to send this user-defined outcome with a specific rubric, uh, max iterations, um, and a description of the task at hand.

**32:56** · And so then Claude will go run that task for us. Um, and so what does that look like in the UI? If you look to this scorecard, um, I can tell Claude, "Hey, I I want to analyze Nvidia."

**33:08** · Oh.

**33:10** · Please.

**33:15** · Okay, great. So it's going to kick off a session to do the analysis on Nvidia. Um, this is going to take a while. I'm going to do the cook show thing and show you a previous session um, of what of what happened. Uh, it's going to take about 10-ish minutes. Um, but here's something I ran yesterday.

**33:31** · Uh, the first thing we're telling Claude is here is an outcome. I want you to analyze Nvidia's most recent, uh, SEC, you know, quarterly filings.

**33:40** · Um, you're going to use Edgar identities. This is where your Edgar identities are. Um, you have memory, so check if you've already done analysis previously and make sure that you use that instead of refiling and researching things that you already know. Um, I want you to find the most, uh, recent form that that I care about and run the analysis over that. Um, and then I want two deliverables.

**34:03** · I want you to write a note in in my memory um, for that specific company and I want you to write a scorecard in a well-defined structured output and I want you to save that in a specific file location. Um, so then Claude went off to work, started calling tools. It didn't find any notes in its memory store.

**34:26** · Um, it uh, looked in a few different places and then it decided, "Okay, I know what to do. I'm going to leverage my sub agents to do the bulk of this work. Um I'm going to spin up a financial um expert analysis agent uh or extractor, and then a risk evaluator analysis. And you can see all of that in the uh console here for full observability.

**34:49** · Each of these lines here represents a thread, and a thread represents the work done by a sub agent.

**34:55** · And so each of the sub agents went off to work, and then when they were done, they let the main agent know, "Hey, this is what you asked of me." Uh and then the main agent woke up, uh got that information from the sub agents, and then uh filed everything it needed to do, and created the deliverable. It created the JSON file that, you know, we specified, uh and it made sure to update the memory. And then the self-supervision started. So it kicked off a sub agent to verify that the outcome that we defined is being met.

**35:21** · Um it looked at the rubric, it analyzed all the work that was done uh in the session, and analyzed the artifacts that it created, uh and it uh decided in the end that this was satisfied, that this, you know, scorecard was delivered, uh that the numbers are well defined, uh that the memory update, you know, was correct, um and everything looked good.

**35:45** · Um I don't I think this is still running, but once that completes, uh you would see a table here of each of those tickers uh because we can extract the reports, the scorecard from the session, and download it. You put it in a database. For this demo, we put it locally, um but I think you get the idea.

**36:04** · Um okay, this is great. But what if you want to do a hundred or or ten tickers at a time?

**36:10** · Wouldn't it be great if I could chat with an agent to build a custom harness that could then delegate work uh for each of the tickers into a different session? And then when it's all done, aggregate the results and give me uh a bunch of scores. Um so that's that's what we're going to do next.

**36:27** · Um we're going to leverage that tool, the custom tool that we created to build our custom orchestration harness in our server. Where when we talk to our main agent at some point, that main agent is going to decide, "Hey, I want to spin up 10 different sessions to do work." We'll get that Oh, I skipped a step. Sorry. We're going to update the skill first.

**36:52** · So, I wanted to show you that these skills are live artifacts that you can update. So, you can improve the skill. In this case, we're adding the ability to look at a new form. And then when you do so, any new sessions that reference that skill will get that new information.

**37:10** · So, this is something that you can continuously update. You can look at previous sessions to see how they performed. We're going to see that at the end of this demo that that happens with with something we call dreaming. But yeah, this this is what's happening. Okay, I'm I'm going to move on to the orchestration bit. So, now that yeah, that basically had skills published.

**37:34** · I think if I go here, we should see Any questions so far?

**37:39** · I know there's a lot to take in. Travis, there's a question over here.

**37:43** · Yeah.

**37:52** · I know someone came up to me asking about like how long it takes to get the credits. It should be only 5 minutes. I know the form says 1 to 2 days, but you should see it within 5 minutes.

**38:02** · I was curious about the the data access from the SEC that the the research agent is grabbing. Does that require some sort of credentials and you're going to walk through the part of how the how that credential injection or brokering works?

**38:17** · Yeah, so for for the SEC, it just requires your email and your name. For this demo, we just inject that in the prompt, but in a real production application, we would use something called vaults. Uh, the way vaults work is you define a secret uh, that you want to you inject in an environment variable. And instead of putting the real secret in, what we put is in is a placeholder.

**38:38** · Uh, and then when Claude is doing work and it wants to use that environment variable, um, it just injects the placeholder value. We at Egress swap it out for the real value only on the host domains that you specified are allowed for that secret. So, if you say, uh, my super secret env var can only be used for the sec and then Claude tries to use it for anthropic.com, we won't inject. We wouldn't do the swap. But when it tries to call the sec.com, it would do the swap for that.

**39:08** · And vaults is essentially like an API or you can use it on console where you just go create a vault, give it a name, you'll get an ID, and then you essentially include that ID in your session as a way for us to authenticate with your MCP, your CLI. For example, you could do like a Google Workspace CLI that you install on your um, sandbox and then you can give us like your API key as your environment credential and again we'll we'll kind of follow the same method that uh, Gabe talked about.

**39:32** · So, that that allows us to essentially manage Vaults also work with OAuth credentials for MCPs and they also work Gabe, I don't know if you want to just show it on on console like the quickly like the vault vault creation.

**39:45** · Yeah.

**39:45** · Um, so you get you can create a vault here and then in a vault you would bundle credentials. Um, so you can have MCP auth, um, maybe you do notion, you know, we have a few predefined things for OAuth things. Um, so whenever you reference a session, you inject that vault ID and it will bundle all the credentials into your session and whenever it tries to use any of the domains that you specified in your credentials, it will swap for the real um, credential instead of the a Yeah.

**40:17** · Um, quick question. What part of the capabilities in the Cloud Agents SDK and what's about it?

**40:25** · Uh can you What what do you What do you mean?

**40:27** · You had the Agent SDK, right? I presumably this is built on top of the Agent SDK. I want to know what part of the capabilities are in the Agent SDK layer and what's outside of it?

**40:37** · So the the Agent SDK is packaged for uh like more more It's like a headless Cloud Code version. So it's actually we built a generic version of that. We took taking a lot of inspiration about the benefits and lessons from the Agent SDK, but we've rebuilt uh the harness to be a more generic not just coding specific thing.

**40:56** · So it's sort of a fork?

**40:58** · Uh yeah.

**40:59** · Yeah, it's basically like its own harness. Agent SDK is basically like a Cloud Code in the form of a binary that you can take and run wherever you want. This is a fully hosted solution running in our cloud and we have our own harness that's heavily inspired by Cloud Code's harness and frequently stay stay in touch for like any enhancements across the board. Uh I I saw another hand in the in the back uh over there.

**41:23** · a question here. Yeah.

**41:24** · A couple more.

**41:24** · Thank you. Uh I guess the question as you're orchestrating between multiple agents, um is there some guardrails that those agents would not go into loops and like consume a lot of tokens um as they're generating or working together?

**41:37** · Um some of that we leave up to you to orchestrate and figure out. I mean, we're If you're building these sort of custom harnesses, there's nothing stopping you from using uh like other providers if you wanted to do a sort of multi uh multi-provider system. Um we are exploring the idea of what it means to do like budget tighter budget controls so that you can say use no more than this amount of money per session, use no more than uh this amount of tokens per session. Um but that's not something we offer today.

**42:09** · Um yeah, go ahead.

**42:11** · More Question, uh earlier you were showing us in console kind of a transcript of the manager and then the sub agents.

**42:19** · And you could kind of go through and see what they were doing. If you were to come across maybe a mistake or like it was going down the wrong path or you wanted to change history. I mean obviously that's what's happened. Is there some way to correct it or to kind of go back to that point in time and kind of start over, try it with some additional guidance? Is there any anything like that in here?

**42:39** · You can steer it. So I could I could I think here if I say send event, I could send a new user dot message event and steer the agent. It'll queue it up. It's you know, you can send like 10 messages at a time and it's fine. We don't currently have a way for like rewind \[clears throat\] and roll forward. But that's definitely something that if if people are interested we would look into.

**43:02** · Yeah, session forking is essentially what you're asking for. And we've we've we've had a couple a few customers who've asked for it and that's it's it's on our road map. So hopefully we'll have it at some point.

**43:11** · Thanks.

**43:12** · Yeah, I just see a couple hands here. If you want to hand Yeah, thank you Rohan.

**43:17** · Uh So Where are you? Okay, okay, go ahead.

**43:22** · \[laughter\] Assuming all of this is running in the cloud like you know Do you guys have any road map to get collective knowledge across these agents like say in this one particular application you have 10 users.

**43:35** · Would would you mind speaking up? It's a little hard to hear.

**43:38** · Oh, so so if you Assuming all of this is running in the cloud and this application is being distributed across tens and hundreds of users and all of them are using it for the purposes of like you know doing this financial research.

**43:51** · Do you have I know you guys have session logs. Is there a collective memory that you guys are looking into or even have a road map of?

**44:01** · We have it today. We actually use it in this demo. So we use a memory store that allows you to share knowledge across sessions. And you can see here that what's happening is the agents are each populating individual information about what they've done so far.

**44:19** · And then I'll show you at the end how you can consolidate that knowledge over time using dreaming so that you can continuously improve the memory stores as different agents run into different edge cases and collectively learn from each other.

**44:31** · Just to follow up on this. So you're storing this in Anthropic's infrastructure. Let's say if you want to delineate that and and have things running in AWS Bedrock and I have my own like data on our clusters or something for sandboxing. Then you mentioned about self-hosting. How much of a lock-in is this piece versus like how flexible is it?

**44:54** · So all of this is API based so you you can extract the memories and put them in different systems if you want to. We don't currently support out of the box other memory providers in the session, but you would just build an MCP or a custom tool to do so. It's the way I would imagine doing it.

**45:11** · And also to add to the initial question about like having user level or global memory, we do allow for attaching multiple memory stores so you can imagine having a user level memory store and then having some sort of org-wide memory store and then you bring both to each session so you can start collecting user level as well as org level memories and then like Gabe said, none of this is lock-in. You can like take your data and go anywhere else if you wanted to. Everything is an API call.

**45:38** · Yeah.

**45:38** · I had a quick question. As you walked through the agent workflow, I noticed that the grader is at the main agent level, right? Like so how do you grade these sub-agent tasks that are happening and then how do you manage memory across those as well?

**45:54** · That's a good question. So there's two dimensions to this. Sub-agents, in the way that we've built them, are meant to augment your context and leverage the capabilities of your of your session by collaborating between them. The outcome definition happens at like an overall arching session level.

**46:14** · You define the outcome and you say this is what I want you to accomplish. The main agent then uses you know use a sub agent to accomplish that work. It collaborates between them and it eventually says I'm done. There is no currently support for like a sub outcome definition.

**46:32** · Quick follow up like so as you have this dreaming feature right like so how do you learn like if the sub agents have some sort of you know you know off course sort of actions then how do you sort of learn from that?

**46:43** · Yeah

**46:43** · today the dreaming is constrained to memory stores. So I'll show you that in a second but basically the way dreaming works is they will analyze the transcripts and the memories created across multiple sessions so that it can update its memories so that future agents know what to pull.

**47:02** · But you can imagine that we can continue to expand that for skills and for prompts and for agent definitions so that you can you have this continuous learning functionality. But right now we just have it for for memory stores. See a hand here and then I'll go back to Hello.

**47:20** · Yeah.

**47:21** · Here.

**47:21** · Where where is here?

**47:22** · Here.

**47:23** · Oh hi.

**47:24** · Thank you.

**47:25** · If you have your let's say company data in either I don't know traditional store or rag or whatever and you want to expose it to this type of agents through custom CLI or MCP what would be the safe path to put it in your environment?

**47:41** · That's a great question. There's two two ways to do this. If you are using if you can access that via CLI with an API or via an MCP you would just create an MCP give it give give a the authentication vault and it would just be able to call your MCP directly. If you don't want to expose your MCP to the internet, we have a feature called MCP tunnels, which lets you create a tunnel from your network into ours, so that you don't expose it to the internet, and we would do it that way.

**48:13** · If if that's too big a barrier to climb, we do support self-hosted sandboxes, so that you can bring your own sandbox, which has which is peered with your network and has access to your applications and services, and the agent would just call the sandbox that you manage and host, and be able to access your your resources that way.

**48:36** · Yeah.

**48:37** · Um, I had a question on dependencies for the environments. So, I saw something you could load in dependencies.

**48:44** · Um, is that at run time or right before um, it's created?

**48:49** · It it's a creation time, and then we'll cache it and reuse that environment across like re- instantiations of the sandbox.

**48:58** · So, can you specify like internal dependencies, or do you have to pick NPM package?

**49:03** · Right

**49:03** · right now, they're all they all have to be accessible via NPM, cargo, pip, whatever, but you can upload files directly into the session if or GitHub repos if you want to install them that way.

**49:19** · Okay.

**49:20** · And one more thing, deployments. I see a tab for that.

**49:22** · Yeah, yeah. I'm going to get to it. I'm going to get to that. Continue to that with the demo, and then we'll we'll do more questions in a second.

**49:42** · \[music\] Okay, so, yeah, let's let's see what this looks like uh analyze Google and Microsoft. Um, so ideally what would happen, and I hope this works live for y'all, um is that uh this main agent is going to um evaluate if it has information, and then it's going to give us a custom tool where we're going to then spin up individual sessions for each of those financial artifacts. So you'll see this dispatch analysis thing.

**50:12** · Um it's going to call it for two tickers, and then it's going to kick runs for each of those. Um so this is how we can orchestrate our multi-session um harness. And each of those sessions has multi-agent uh that are doing collaborative work, and each of those uh also have outcome definitions so that there's self-supervision happening using memory stores to learn from one another, um etc. etc.

**50:37** · Um so let's move on to the finale, which is um what if you want to do recurring work?

**50:43** · What if you want to do uh you want to have a list of companies you care about, and you want every day at 9:00 a.m. or first of the month to do the analysis over all of these companies uh on a schedule. So that's what deployments are. Deployment is everything is API-based, so we you can obviously interact with our platform via the console, um but the main way that we intend to you for you to interact with it is via the API and the SDK. So you can build uh custom UIs and custom workflows.

**51:08** · Um all of these are just building blocks uh that you can compose together to build your application into something bigger. Um so you can see here what Claude did is it created a uh deployment, um and that is right here. A deployment is takes in a agent definition. Uh in this case, it's this uh research uh desk weekly memo using this specific agent.

**51:36** · Um it takes in a schedule uh of when it's going to run, and it gives it an initial set of messages that it's going to run with. You can also pass in uh resources like uh uh memory stores or GitHub repos or files that it's going to use on each of those. Uh, and so what this means is that every, I think this is, first of the month at 1:00 p.m. or something like that, it's going to run, um, this, uh, specific session. I could run one now, so I could trigger it via the console. It's going to do that.

**52:03** · Um, but I could also build a UI for it, and that's what we've done here. Um, so I can, you know, I have all the crowd, I can list and and search, uh, for my deployments, and then I can also kick one off, um, at any given point.

**52:21** · And I don't know why they're failing, but I'll ask Cloud about it later. Um, and it, this has come up a few times, which is, what about dreaming? What about self-improvement?

**52:30** · Um, so before I get to your questions, which I'm sure there are many, uh, I'm going to show you a preview that we've, uh, have out for for dreaming. So what dreaming is, it lets you select, um, so, okay, before I show you a previous one, it lets you select a memory store.

**52:47** · In this case, it would, we'll use the memory store that we've been using. You can select a model. Um, you can give it custom instructions if you want to, but we'll use the default prompt. Um, and then we're going to let it, uh, run, uh, the last 30 days of sessions through this streaming analysis. So when I click start dreaming, what it's going to do is it's going to spin up a session, using managed agents actually, um, spin up many sub agents to analyze the transcripts of each of the other sessions that we told it to evaluate it.

**53:17** · All of them would use the memory store.

**53:19** · Um, and it's going to analyze, hey, did the memory store encode all the information that was required? Did a session, uh, run into any issue that, uh, that caused problems? Can we learn anything from it? Did this happen multiple times? Can we update the instructions in any way? And you can see here what it actually did is that it found that the skill that we created actually had a few gaps, um, on the way that it was written, and it updated the memory store to tell it even though there is a skill, you should extend this knowledge with the fact that we've learned from it.

**53:48** · Uh and you can imagine that we will continue to extend this to not only improve memory stores, but improve skills directly, uh agent prompts, sub-agent prompts, etc., etc. Um that's that's it. That's the demo. I Sorry about the Wi-Fi. I hope you follow uh later on when when you get home. Um and let's uh keep going with some questions.

**54:10** · Yeah, we we can all take questions.

**54:11** · Yeah, we have we have a question over here.

**54:13** · Yep.

**54:15** · Uh thank you for the demo. Uh we didn't see any uh telemetry instrumentation in the agent. Is that a default native feature?

**54:23** · What what do you mean by telemetry?

**54:24** · Because you have the full observability of all of the events uh that happened, right? If you go into the console, you can see it live, but you can also obviously get it from the API where this transcript view is kind of like a nice view, but if you go to debug, it's every event that occurred in that session, so you can see exactly, for example, when did we start calling the model? Uh when did we finish calling the model? So, you can get latency metrics in that. Is there something else that you mean by telemetry?

**54:50** · Yeah, uh the thing is that uh usually in software development cycle, you kind of define what you want to observe. Uh how did we kind of pick what did we want to observe?

**55:00** · Uh right now you get all of the events, and you just filter them on your end. If there are things that you think are missing, uh hit us up, and we'll talk about adding them.

**55:09** · Okay.

**55:09** · And can I bring my own observability stack in here?

**55:13** · Uh you mean like export to OTel?

**55:15** · Yeah.

**55:16** · Uh you you could because it's an API, you could build that connector fairly easily. Uh we just everybody has different requirements, and we we don't want to be opinionated, but everything is just API calls.

**55:28** · Mhm. Thank you.

**55:29** · We have a question.

**55:30** · Uh I I had a question. So, how long can these agents run? I I I know you mentioned this dreaming thing, but can you run them indefinitely or do you see that persistent store keep increasing in size and at some point you need to recompact it offline or something?

**55:47** · We are running compaction for you so that you can run these for days. We've seen 10-hour sessions in production from some of our users.

**55:55** · So you could run these agents like for a year or indefinitely in theory.

**55:59** · Yeah.

**56:00** · Are you talking about running the agent for a year or you're talking about like one specific session that keeps going?

**56:05** · No, basically the agent if I had to if I had a task that I need to do every day, can I just keep it running for 6 months?

**56:11** · Will it not blow its persistent store?

**56:14** · That's right. Yeah.

**56:15** · And is there any orchestration piece like where I could have three agents agent A does something and delegates to B and C? Is that some capability that you have or For for now you would spin you would do sub agents and you'd tell Claude what you want. We find that there's a desire as humans to constrain what Claude does in the way it does it.

**56:37** · As Claude gets smarter, we have continuously removed those guardrails and let Claude just let it cook.

**56:43** · Let it do what it thinks is best. So right now you think maybe three sub agents is the best topology for it, but if we just let Claude figure that out, it actually ends up outperforming But but any topological or like graph based workflow thing in the UI here like where I could have Not yet. Not yet. Not yet, but but maybe soon. You you can probably just like speak up.

**57:10** · Yeah. Sorry. Sorry. We'll come back to you.

**57:14** · Hey, over here on your right. I guess.

**57:18** · So question.

**57:20** · Looks great. A lot of integration points. What I'm curious about for you know an organ a complex organization that potentially manages multiple agents, Um, you know, I I I think they want some sort of separation, What is What is I guess the recommended approach for uh a complex organization that has those different agents in here to effectively manage?

**57:47** · We We have workspaces. That's our primitive today where you can put different customers in different workspaces and then uh segment them that way and give access to specific users into those workspaces. Uh but we know that there is still a gap in what we offer and um that's that's something Yeah, R back is on our road map. So we we do want to provide more like granular controls. So right now workspaces like a clean way of like separating your agents where you have like a group of people access to workspace A and they can access all agents within that.

**58:18** · You can have workspace B with like a different set of users that can have different levels of access.

**58:25** · So, hi. Excellent presentation. Really excited. Uh two questions. One is deployment. My understanding was that a deployment is like a snapshot, a moment in time of all the agents.

**58:38** · No?

**58:39** · Deployment is essentially a way for you to run sessions for a specific agent on a schedule. So you can say like, "Oh, research desk agent, go research Nvidia once every quarter." And it'll just create a session every quarter to go research and produce you that report.

**58:54** · And then memory, which is a state, is persisted across all sessions.

**58:59** · That's right.

**58:59** · You attach your memory store to the session. So you decide which which session you want to attach which memory store to. So the memory store is like a independent entity that you just attach whenever you need to.

**59:10** · Right.

**59:10** · And the final question is harnesses. Right, one, what is harnesses for you because everyone have their own definition. And second is the confident, right? So when I change something here, how do I know that it's not Mhm.

**59:26** · is working as I expect. Right, my own confidence as a developer.

**59:30** · Um for you're right. Everybody has a different definition of a harness.

**59:35** · Uh we when we talk about a harness in CMA, we mainly mean the tool loop execution. So, managing the context and managing the session state and making sure that the agent can do the work that it wants to do. When most builders talk about harnesses, they they really mean you know, they really mean um the ability to coordinate multiple agents and sessions together as a unit of work to achieve some sort of bigger task in a topology of sorts.

**1:00:02** · Um we're giving you the abstraction of a single session as a unit of work for you to go out and build your harness uh with it as the session being one of the primitives.

**1:00:13** · Um And then your second question about how do how do I know how my agent is performing?

**1:00:17** · Our best recommendation would be to run evals on your agent with like different types of tasks that you want the agent to perform and see how the agent does on those tasks. Um outcomes is a really good way where we steer the agent for you to get you the specific outcome where you can define an exact rubric for like hey, this is the exact outcome I want and you can define max iterations and the agent will keep going until until it gets you that outcome.

**1:00:42** · Yeah, the the the verify agent that that Gabe talked about.

**1:00:45** · Hi.

**1:00:46** · So after Cool. Hey, thanks for the demo. I enjoyed it.

**1:00:52** · Um my my question at the core is a bit about how to choose between skills and agents. And I wanted to ask how would you all say what's like the fundamental difference? Is there an advantage to the harnessing that surrounds an agent that makes it produce better results than a skill?

**1:01:08** · Um and one of the reasons I'm asking is cuz uh I'm afraid of always investing in new kind of like I guess harnessing and tooling around models and it's uh it can be kind of tiring always trying to do new thing.

**1:01:21** · Um so yeah, I just want to hear what you think is like is there a big difference and is it going to change anytime?

**1:01:28** · Yes, no.

**1:01:30** · The question is thick harness, thin harness, thick skills is is a question that's constantly evolving. I think what we find is that as Claude gets smarter the boundaries and and and help that we want to give Claude start to melt away and disappear. And so, what you need today might not be what you need tomorrow. The boring answer is just run evals and and evaluate these things. That sounds exhausting obviously like Yeah.

**1:01:56** · every time a new model comes out I need to evaluate all these things.

**1:02:00** · What what we find is skills are a good abstraction today. It gives the model enough information to do what it needs to do, but I presume that it will start to shift and melt and become thinner and thinner where the model will just be able to do things on its own without any special requests and instructions down the line. So, uh multi-agent seems to be more useful in my opinion, but your your mileage may vary on your task.

**1:02:29** · Hi.

**1:02:29** · Hey. Hi.

**1:02:30** · So, my question ties up to last two questions and especially on top of evals. One thing I'm excited about is dreaming, but how will dreaming actually affect the final outcome? Something that's where evals come into the picture.

**1:02:44** · But you can have multiple iterations of dreaming such that can go in different directions. So, is there a plan or do you already some automated kind of dreaming with run with evals and see that hey how did the different direction go into, which one should we pick based upon what's going on?

**1:03:02** · Yeah, so so it dreaming what it does is it looks you can choose the duration for which you want the agent to dream over. So, you can say I want to dream over this agent session over the last 30 days and then it'll look at all the transcripts and analyze what task you're trying to achieve and then come up with like a new memory store that's more geared towards like what you were trying to do.

**1:03:21** · And we typically will run evals on our end to make sure that dreaming is providing you with better outcomes and we've seen customers were able to get but get a significant improvement on their evals by running dreaming and then using the new memory server. But again again everything kind of ties back into evals so like that that's how you would know whether something is performing as you expect it.

**1:03:50** · Mhm.

**1:03:52** · Yeah, I think it'd be good to have your own set of evals. Um The other thing is Yeah.

**1:03:56** · dreaming is in research preview so these are early early it's like a big experimental thing. We've seen uplift on it generally but this is we we hear you right like how do I gain the confidence of this is Yeah, it's like evals connected to dreaming and then we can find out multiple pathways that they that has been taken and decide oh this makes more sense because even though nine sessions may have been saying that it this is wrong.

**1:04:22** · Mhm.

**1:04:22** · One says that hey this is good. So if you just rely on that session dreaming thing I feel like we may not be grabbing all the insights without evals.

**1:04:31** · If I tell you just to trust me is that enough?

**1:04:34** · \[panting\] Thank you.

**1:04:37** · Yeah.

**1:04:39** · I thank you very much. Um this is very impressive. Uh those of us who have been working with cloud code for a year or more um have been doing things that are similar to this but this this nice to see this in a really mature form.

**1:04:52** · Um one question I have is how much of this was just built on top of cloud code?

**1:04:59** · That is if somebody was you know ambitious could they could they build something similar to this?

**1:05:05** · And um what I wanted to ask you was uh encourage you to keep things open. Uh some of us are already harvesting what's in the uh JSON session files uh and starting experiment with things like uh hepa rag and that kind of thing for for managing \[clears throat\] the um the memories and um and creating a a memory pool. So, uh congratulations.

**1:05:27** · Thank you. Please keep it open and um can we Is there Are you doing anything here that's not just built on side on top of Cloud Code? Thank you.

**1:05:37** · We we took the Cloud Code harness as an inspiration. We found that it was very well attuned for coding tasks um and different it's different levels of flexibility for other tasks. We're building an API where we want you to bring your context, your information, your capabilities and build on top of it. Where Cloud Code is trying to give you a a a product out of the box.

**1:05:59** · So, we have slightly different uh you know, value uh props. Um and so, it's not just uh Cloud Code in a box uh though though you know, I I ideally it performs as well if not better in all sorts of tasks. Um so, not not exactly, but it's definitely inspired and motivated by by some of the uplifts that we have seen from Cloud Code.

**1:06:23** · And and Cloud Code is a terminal tool and we obviously want to be an API product that and and infrastructure uh that is going to scale, that's going to be reliable. So, there there there were like challenges that I talked to you about um in the beginning of the presentation that we really worked it in to make sure we're providing a really solid um product for you all to use.

**1:06:46** · Yeah.

**1:06:46** · So, for AWS Bedrock, is there a console like Cloud Console like you have here? Uh quite straight great for question was Yeah, I just want to manage and see everything.

**1:06:56** · This is not available on Bedrock, but it is available via Cloud Platform for AWS. So, there is a AWS version of console that you could go use this one.

**1:07:08** · Yep.

**1:07:09** · Yeah.

**1:07:10** · First is there any how to say is there any restriction on the model to be used like non-entropic models?

**1:07:18** · Just like a cloud code I can run on non-entropic models.

**1:07:22** · For now we you Yeah, it's cloud models only for now.

**1:07:26** · Okay, so so the second question is what about end user use? Do they have to have a console accounts in order to use it or just a free well I can create a custom UI for this and they can use it.

**1:07:38** · So cloud console helps you with creating your API key. So that's how you get access to our APIs. So you cloud you're not paying separately for cloud console. It's free to sign up. You create an API key and then you're paying based on like token usage.

**1:07:52** · So for for for the case like SAS like maybe we have multiple tenants, right?

**1:07:58** · So in order to provide this agent what kind of how to say model you have already depict on so that we can follow for example what kind of each company are supposed tenant are supposed to have a different space or or even there is a sub module for this each tenant. So are we going to how do we actually going to organize that in term of this?

**1:08:24** · We we we have seen that the best model for multi-tenancy is not bring your own key because you lose observability because it runs on your end users API key rather than then your so we encourage you to model things with workspaces as a tenancy primitive

**1:08:40** · and we're improving that so that it's easier and easier to build on top of this for multi-tenant applications like Yeah, so I think currently you could either have put all your customers data into like a single workspace and then you maintain a mapping on your end on like which agent maps to which of your customers. Alternatively like Gabe said you could create a workspace per customer of yours but that can get more complicated cuz then you have to like recreate your agent.

**1:09:06** · So so is any you see the examples that people did the additional security layer or RBAC layer over the this workspace because to me I may be a little bit you know Yeah that that would probably be like a good good way to do it right now cuz we don't have any R back uh controls on our level

**1:09:26** · other than like workspace so everything within your workspace is accessible to everyone in the workspace but we are working on making our back better and then making the experience better if you're working with cloud managed agents but building on behalf of your customers and how do we make that easy something So so is there any way you can show how to scale this if there is a multiple how you say tenants working on that?

**1:09:48** · Yes.

**1:09:48** · any scaling parameters like what is the how you say the minimal pod or whatever these parameters that's was yeah.

**1:09:58** · Uh I mean you you're you're defining on a you can create as many sessions as you want.

**1:10:02** · Yeah.

**1:10:02** · Like there's no limitation. I mean we have some rate limits obviously but there's no scaling parameter for you to say now I need to run a 10,000 pods.

**1:10:11** · So so currently no no such thing as like HPA in the Kubernetes like you can do these kind of settings scaling parameters right like time out or whatever.

**1:10:21** · You you don't need that that I think You don't need to cuz we're managing it all for you. You're just making API calls that's all.

**1:10:27** · Okay

**1:10:27** · okay sure.

**1:10:29** · Thanks for your answer the last by the way the offering link does not work for me. I'm not sure if it's the only one yeah. Thank you for the sharing.

**1:10:38** · Thank you.

**1:10:40** · Yeah go ahead.

**1:10:41** · Hi.

**1:10:42** · First thank you very much. I've been having a ball with everything that you've been releasing and I'm really interested in how you're using UI. You're spinning up a server you're distributing this but how might we deploy that either internally but I'm interested in to sort of a customer base. If I want to make for example an astrologer Mhm.

**1:11:05** · Um that person has to enter sensitive data. So it's actually really nice for me to be able to like have that in a sandbox.

**1:11:11** · a layer. Yeah.

**1:11:12** · So there are some procedural things. You get like a star chart example. I'm not building this but it it's a good example. Like I can have a sub agent do an interpretation that could last for like 90 seconds. It could create some assets etc. When the outcome is met it could shut down. So this gives me a way to actually just make a really clean implementation where all I need is off.

**1:11:35** · Yeah.

**1:11:35** · And then everything can spin up from there.

**1:11:37** · Yeah, exactly.

**1:11:38** · are a couple of things like MCP channels that kind of point to this with like fake chat for example. A way for you to kind of just use Claude and have a channel to communicate with it through UI.

**1:11:51** · But I'm seeing a lot where you're just spinning up a server inside of a project that's easy to distribute internally but how can you deploy that at scale?

**1:12:00** · Um I mean we've this is being deployed today at scale production for example notion external agents are built on top of this. So this is something that exists today that you can go and use and basically leverage Claude managed agents through notion and Atlassian for Jira integrations for example. Uh there there's definitely ways to do it. I think if you have specific questions we can talk uh Yeah, we we we can talk after this.

**1:12:25** · But typically you would probably build your product your UI that you're distributing to your customers and then calling into us for like your actual agent.

**1:12:32** · The phrase everything yeah. Everything is through the API.

**1:12:36** · Everything's through the API.

**1:12:36** · That's right. That's right.

**1:12:37** · So you would manage all the API calls and build your product and UI around that. Yeah.

**1:12:44** · Hi.

**1:12:45** · Hi. Hi first thanks for a great workshop and demo and uh uh my question is not really to like the agent itself it's just like I saw the and so we just released the Sonnet 5.

**1:12:56** · Yes.

**1:12:56** · So I just was wondering if any anything you guys could share with us. Yeah.

**1:13:03** · It's a great model.

**1:13:03** · Yeah.

**1:13:04** · \[laughter\] Try it.

**1:13:09** · It is supported in Cloud Managed Agents. Go go give it a try.

**1:13:13** · You can use it today and see.

**1:13:14** · Hey there.

**1:13:16** · If we've got business partners that are using like Cloud Code today, some of them more tech-savvy Cloud Code to build some like spot solutions for specific business cases. What do you see as sort of the level of sophistication up level to start using manage like a managed agents instead? Cuz it seems like more powerful, but the you know Cloud Platform could be intimidating to folks that aren't engineers, let's say.

**1:13:38** · Yeah, I think I think the console quick start is probably like the part of my demo where you're literally just like telling Cloud the agent that you're trying to build should make that pretty easy for even non-technical users to come in and build their first agent, but obviously this is an API product and is naturally going to be a little bit more intimidating, but they're very comfortable with Cloud Code. We do have a managed agent skill with Cloud Code that basically just like in natural language will walk you through building your first agent and that would probably be my advice to try it out.

**1:14:07** · I think the biggest difference is Cloud Code you're building personal agent. With this one you're trying to build probably an agent that's like available to like your team, your internal organization or you're building a product that you're shipping to your end customers, but if you're building personal agents Cloud Code is still a really great tool to continue doing that.

**1:14:26** · Are there any skills to kind of like take something that exists in Cloud Code and translate it into something that's a managed agent?

**1:14:32** · Mhm.

**1:14:32** · I There's a skill to interact with our API so that Cloud is probably good enough so if you say, "Here's what I did in Cloud Code and here's a skill to call the API, make the translation." I feel pretty confident on 5 will will do it for you.

**1:14:49** · My question is about enterprise. There are a lot of enterprises who would like to run these things in house because they have sensitive data sets that won't want going out. Also, they may have already set up their own secure proxies to Anthropic's models.

**1:15:05** · Do you guys and also the other question was about scaling? So, within the enterprise now you can actually allocate compute to scale it our own way, right?

**1:15:14** · So, and on print kind of solution. Have you all thought about it?

**1:15:18** · Definitely been a customer asked from a bunch of our enterprise customers and and we're seriously thinking considering it at the moment, but we don't already have something that we can we can share with you, but we're we're we're seriously considering it.

**1:15:33** · Excuse me. Could you show the last slide that showed the QR code of the workshop?

**1:15:40** · Are you looking for the repo or the credits?

**1:15:43** · The repo, okay.

**1:15:58** · \[music\] We have a question here.

**1:16:09** · Hey.

**1:16:12** · How do you CICD the agent configs?

**1:16:16** · That's a great question. So, we have something called Anthropic CLI which is CLI that basically wraps our API to make calls and allows you to do sort of Terraform like things where you pass in YAML. So, you can put your long-term resources in YAML in your code base and then build CICD to basically update the Anthropic with Anthropic CLI using those yammels every time you make a change to your to your resource.

**1:16:46** · Does that make sense?

**1:16:47** · Got it. Uh so I assume you guys use the same internally too.

**1:16:51** · Yeah, that's how if if we need to build durable long-term resources, we just we can check them in.

**1:16:56** · All right. Thanks. Thanks.

**1:16:58** · Um so I think you mentioned you can send messages whenever you want. Um can you still send messages if the model's waiting for a a custom tool result?

**1:17:08** · Uh not when it's waiting for a custom tool result. We basically pause execution uh at that time. Uh but if the model is doing other work, uh then we do allow you to queue up messages. Um but when it's doing a custom tool result, we're expecting you to send that. Um so because of ordering purposes, we we block the calls.

**1:17:26** · But what happens if you do send the message?

**1:17:28** · You'll get a 400.

**1:17:29** · Okay. Makes sense.

**1:17:32** · Uh there was an ask to see the QR code slide one more time.

**1:17:36** · Uh The uh the credits one. Yeah.

**1:17:43** · Any any other questions? If you're if you're shy, we Yeah, we'll hang out after for any any questions you don't feel Yeah.

**1:17:56** · Yeah, I'm looking through the repo.

**1:17:57** · There's a lot of interesting workshop talks. Is there anything that's missing from that like slides that would help us go through other sessions like that you can post or is it pretty much self-explanatory through the the readme files? They just like have you know, cuz you had like a skill that did workshop.

**1:18:13** · Yeah, yeah. The other workshops came from our code with cloud conference. Um most of which you can find online uh for the version we did in London about a month ago.

**1:18:23** · Yeah, all the all those talks are on YouTube if you're interested in the other repos that are in there, but this one should give you like a pretty good overview and it's pretty similar to what we've done at other conferences.

**1:18:34** · Yeah.

**1:18:35** · Yeah, so just going back to eval. Can you talk a little bit about you know how you guys are maintaining quality and best practices around the the e-val harness?

**1:18:43** · Uh yeah, we run a lot of e-vals, especially as new models come up, as new capabilities come up. We have access to the models before you all do, obviously.

**1:18:53** · Um so one of the things that we as a managed offering want to make sure we do is that we update our assumptions about the harness as early as possible so that we can remove things that are no longer needed. Uh and we do all of that in a e-val base. So we have internal tooling that basically looks like different data sets that we can then run our different sessions. It's because it's all in the cloud, it's easy to say like spin up 10,000 sessions to do this uh all in parallel.

**1:19:18** · Um and then we evaluate those results and tune prompts and tune assumptions, remove things, add things uh to make sure that for every model release, we're doing the best we can. Uh and we're evaluating all sorts of things for generic purposes, not just coding.

**1:19:37** · So So how does that extend into the agents that we would build? Is there a recommended path for um for e-vals or is it kind of just bring your own solution?

**1:19:44** · Uh I think the the best advice we can give you is to get high-quality data um to evaluate over. I think Claude Claude code is pretty good at building an e-val for you, but garbage in, garbage out. We've seen that some of our initial ideas for how to evaluate things were sort of ill-defined and you get 100% but what does that mean in performance? So iterating on your data and making sure that you're setting up the problem correctly.

**1:20:11** · Um I know it's like not uh out-of-the-box solution, but it generally the advice that we've seen works.

**1:20:16** · And you can probably look at like your historical sessions and like what results you got and then sort of try to score it and see how the model's doing. Um that would be a good way of like building your data set, looking at your historical sessions.

**1:20:30** · I have a question over here.

**1:20:32** · Hey, thanks for sharing. Uh I have a question about how to share those agent and all the resources across all the the entire organization. The reason I'm asking is because we use Cloud Desktop quite a lot. We're building shared skills, we're building shared connectors, but for the everything you shared today, for example, agent, memory store, or MCP channel, can we actually share them or can we partially share them across the organization to different departments? So, what is the boundary? What is the privilege about those resources?

**1:21:03** · Are those resources bonded to my account or how can I control this? So, what's the what's the way to do that?

**1:21:09** · They're bound to your workspace. So, any API key within your workspace can have access to the resources that So, can my can my teammates edit or modify what I'm building or is Yes.

**1:21:22** · complete control, right?

**1:21:23** · So, I think you're Cloud platform admin.

**1:21:26** · So, you'll have an org for your organization, and then your admin will be the one setting up the workspaces and deciding who gets access to which workspace. So, I think you would basically design your workspaces depending on your access control. You'd probably want to do like whatever group of people you want access to resources X, put them in one.

**1:21:46** · So, you can share whatever you want, even partially of the you know, you build an agent that can do something, but I only want to share part of that.

**1:21:52** · For example, I share the memory to someone, I share the MCP channel to the others. Is that possible? Or I need to share the entire text stack of what I'm building?

**1:22:01** · We don't have fine-grained controls of like this is shared, this is not, but you as a as a builder and integration would be able to control that uh pretty granularly so that your end users can have access to partial sharing.

**1:22:14** · Cool. Sweet. Thanks very much.

**1:22:15** · Thank you.

**1:22:16** · Yep.

**1:22:18** · Yeah, so basically we can generate a lot of code with a lot of agents, and then we're getting to the bottleneck of reviewing that code, making sure you can actually merge it. Um how do you guys think about that in terms of are you deploying? Like I see you deploy every 30 days, which uh might be a different definition of deployment, but is it deploying something you can actually test to make sure it works well, or how are you reviewing uh this many lines of code from all the agents?

**1:22:46** · So, the the original workshop that we wanted to do with actually answering that question, how do you how do you build agents to review code? Um what we found is you can build an integration with CMA, so that on PR it kicks off one, two, three, many sessions with many sub-agents to evaluate what has changed and find bugs.

**1:23:06** · Internally we we have uh these sorts of agents do a lot of the uplift for us, and we've seen that that enables us to uh reduce the amount of time we need to spend on a per PR basis, and reduce the number of bugs, and keep the quality uh high. Um but this is partially an open question of now we've removed the boundary of uh typing and exploded the number of PRs we can make per day, hour, second.

**1:23:35** · Um how do we keep up? And we're still exploring that, but Yeah.

**1:23:39** · CMA's part of the answer, I think.

**1:23:41** · Yeah, and you can iterate in a loop, you know, to like review, add comments, review until it's done. But then at some point you still need to run the thing to make sure it works well locally. So, I think that's where the deployments can come in, where you can um you know, auto-deploy something that you can test with a custom deploy agent, like you said.

**1:23:59** · Um it just depends, like if you have different environments for each branch, but You you can run your application in the sandbox as well, and have Claude self-validate the changes that it made.

**1:24:11** · Mhm.

**1:24:11** · Um and make sure that like it acts as a QA agent as well.

**1:24:16** · Are these like long-running sessions that you can go in and actually play around on the UI?

**1:24:22** · We don't have a kind of tunneling today, but So, you would have Claude go in there, play around with a browser.

**1:24:28** · That's right.

**1:24:29** · And then invalidate it. And then maybe even give you back a video, maybe.

**1:24:32** · Yep, exactly.

**1:24:34** · Cool.

**1:24:35** · Thanks.

**1:24:37** · Any other questions?

**1:24:38** · Hello.

**1:24:39** · Hi.

**1:24:39** · Uh for an enterprise company, if at all we want to maintain true tenant isolation that we want to support, I heard that you are not supporting yet the enterprise company use cases probably.

**1:24:52** · We're not supporting on-prem.

**1:24:53** · On-prem.

**1:24:54** · Yeah.

**1:24:54** · But what if I want to have uh let's say I have 100 customers that we support as an enterprise company. Can I have separate Claude managed agent instances Yeah.

**1:25:05** · per company of ours that we want to support. Is that a viable option that you support? Is it only one instance that we get, or can we get one instance per company that we support as an It's however you choose to define it.

**1:25:19** · You can define an agent per customer, and then that way the data will be segregated. You can use a workspace per customer if you want like true isolation, you could do an org per customer. Uh so, it depends on how you want to set up uh your agents, and you would probably want to maintain that mapping of like which customer maps to which agent.

**1:25:40** · Okay.

**1:25:40** · Yeah.

**1:25:43** · I think I I think I have a follow-up question. So, just to given the scenario that uh we have two customers, and we want to build the agent once, but the agent going to be shared by the two customers.

**1:25:57** · How to achieve that?

**1:26:00** · Th- Th- There's many ways to do it. You could do it through automation, so you could have your agent definition live in YAML in your code, and then build tooling to update it to both of your workspaces, and basically synchronize them. Or you can model everything in a single organization, and then do the the modeling that way.

**1:26:17** · Uh So, you you could create like a single agent across all your customers and then you manage the mapping of like which customer is using which session.

**1:26:25** · yeah.

**1:26:26** · Yeah, then in in which workspace I I create this agent?

**1:26:31** · Yeah, if if you do it per workspace, then you need we give you tooling to synchronize a single definition in your code to multiple places so that whenever you update it in your code through CI, you can update all of the definitions at once.

**1:26:45** · So, you can either make a copy of your agent, which is essentially a template of system prompt, model name, tools, and you can like make a copy across every workspace. Let's say you go down like the one workspace per customer, or you can just put all your customers in a single workspace and then you maintain the mapping of which either you do again have like copies of your agent or you use a single agent and then have the mapping of like which session maps to which customer.

**1:27:11** · We have like a metadata field on the session where you can put in like let's say a customer ID, so you know which session maps to which customer.

**1:27:20** · Okay, that you know, like putting all the customer data in one workspace, how do we satisfy the data segre- segregation uh Yeah.

**1:27:30** · requirement, you know.

**1:27:31** · Yeah, if you if you care about data segregation, then you need to put them in individual workspaces and the resources are allocated per workspace. But there's basically tooling to enable you to do each of each of those things.

**1:27:42** · And when you say data segregation, like is is that like a legal requirement or is that something that you want to Yeah, something legal like customer doesn't want to share data with other customers, you know, they want to dedicate.

**1:27:55** · Yeah, you do it per workspace.

**1:27:57** · Okay. Okay. Thank you.

**1:27:59** · I saw a question here.

**1:28:01** · You have to speak up or Um is there a way to modify compute environment, meaning uh in some cases I may need to have higher memory for my agent to do the work or I need a GPU for my agent to actually do the work.

**1:28:20** · Is it supported in this or To to the today if you want to do custom resource allocations for your sandbox, you would use self-hosted sandboxes. You would use something like modal that has GPU offerings. And we have cookbooks and kind of first-party integration so that you can hook up your modal instances to run your agent loop inside of modal instead of our provided sandboxes which today are all the same.

**1:28:46** · So if you care about different scale, you would use a different provider for that.

**1:28:49** · And do you have like a list of specifications of what the environment these agents have access to?

**1:28:56** · Yeah, you you can find that in our docs and you can find cookbooks to integrate with third-party providers as well in our docs.

**1:29:02** · Yeah, we have a bunch of cookbooks on like how to work with modal or EB2, Daytona, whatever provider that you want to use for sandboxes. Yeah.

**1:29:10** · Yeah.

**1:29:11** · Hi.

**1:29:11** · Hi. Thanks again. So out of curiosity, how to build a similar version of Cloud Tag using CMA in a different chat channel, especially for the multiplayer mode?

**1:29:24** · Yeah.

**1:29:24** · Uh, this definitely something you could do today where you would on a per thread level map it to a session. And then anytime a user messages that session, you inject that as a user.message. Letting the agent know, "Hey, this is coming from Gabe." Or maybe it's coming from Priyanka. And so everybody can message uh that agent independently. You can have it share memory across sessions so that it learns uh from each other.

**1:29:52** · You can give it tools to reply back uh using like the Slack post tool or something like that so that the agent can decide when it wants to post. You don't necessarily want to just mirror whatever the agent is responding. You want it to be explicit. Uh but you could definitely model this uh using CMA and And if you wanted to be like Cloud Tag, you'd probably do like one agent per Slack channel, and then every agent has its separate memory and only has access to messages within that Slack channel.

**1:30:22** · Yes.

**1:30:23** · Hey, thank you for the presentation.

**1:30:25** · Very useful.

**1:30:26** · Quick question in terms of looping and doing long runs in this Cloud console, like how do you see that?

**1:30:37** · Is this something you have like some specific module that I I'm not finding or are you you're planning to develop that more in the future?

**1:30:47** · Thank you.

**1:30:49** · Do you mean how do we provide the observability for really long sessions or No, no, no. So, more focus on using this platform to build those long-running agents like hours and hours like last 6 hours, for example.

**1:31:06** · Is this something that is already embedded in what you have built in the agents or I'm more curious to know if you are developing something specifically for that or how you see that trend?

**1:31:18** · The outcome system that I demoed is the best way to do really long sessions because you define an exit criteria. And Cloud will just keep going until it meets that criteria. And it could be a really long task like you know, rebuild blank. And it will just mercilessly iterate until it matches the the rubric.

**1:31:40** · There's nothing special you would need to do to get the session running longer than 6 hours. It should it should just keep keep going.

**1:31:48** · One quick follow-up. So, if I run the agent for hours and hours and I want to understand like checkpoints status, the best way to that will be through the session tab?

**1:31:59** · Uh yeah.

**1:32:00** · session event stream. Yeah, there's an events API on under the session.

**1:32:03** · Okay.

**1:32:04** · You could have a custom tool called like update status for human or something like that. And Claude would on interval to whenever it feels like it's made progress, call that tool and give you a status update.

**1:32:17** · Thank you. Thank you very much.

**1:32:19** · All right. Any other final questions?

**1:32:21** · Yes.

**1:32:21** · Um following up on that previous question about using this for Claude tag or a similar functionality, I've been uh analyzing a whole bunch of uh agent frameworks.

**1:32:34** · So, if you get a message while the um agent is waiting for a custom tool result, for example, human in the loop, um you said it would 400. Do you have uh any suggestions on how you would deal with that?

**1:32:47** · Um Can you do custom tools on a sub agent?

**1:32:52** · I forgot.

**1:32:52** · You you could do custom tools on a sub agent.

**1:32:53** · cuz you could basically have like a sub agent that's handling your custom tool, and then that way your main kind of coordinator agent always free for receiving.

**1:33:02** · In the API, can you directly return a custom tool result for the sub agent's tool?

**1:33:09** · Well, the sub agent would emit the custom tool use, and then you would pop- populate it back to that.

**1:33:13** · So, essentially, you you define like your main coordinator agent, and then you can say agent A can talk to agent B and C, and then agent B is the one, let's say, processing your custom tool.

**1:33:23** · So, then your agent B definition is where you'll define your custom tool, and then that's the session thread that you would listen to to get the Is that a different session thread or the same thread?

**1:33:33** · it's part of like the same core session.

**1:33:35** · It's It's a different thread, technically, but you only interact with the main thread, and we correctly delegate it cuz we know where it needs to go based on IDs. Um but And then the main agent will pass it on to the sub agent.

**1:33:48** · So, the session is still idle even though the If If If a sub agent is doing work, it's not idle. It's But like if the main coordinator agent is idle, the sub agents could still be doing work.

**1:34:01** · Yeah, you you you can see that here.

**1:34:02** · Okay, that's really impressive.

**1:34:03** · This uh gap here, the main session is is idle. The main The main thread is idle, while the sub agents were doing work.

**1:34:09** · And they could be waiting for tool results.

**1:34:11** · Yeah.

**1:34:11** · Yeah. So, if you're trying to do something where you want like the main agent to be always chatty, then I think the coordinator pattern works pretty well for that.

**1:34:19** · That's awesome.

**1:34:20** · I think we're we're at time, but we'll we'll be just outside if you want to come talk to us. Uh thank you for having us.

**1:34:26** · All right. Thank you so much.

**1:34:44** · \[music\]