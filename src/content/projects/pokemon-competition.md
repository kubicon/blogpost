---
title: 'Pokemon competition'
description: 'Kaggle Pokemon TCG AI competition'
pubDate: '2026-10-08'
abstract: "Kaggle is hosting another round of Pokemon TCG AI competition. In this project, I am trying to leverage my knowledge from game theory and reinforcement learning to train an agent that will learn from self-play to get the best placement I can at the compettiion. The final goal is to have an agent that will both build the deck and then play according to it. TCGs are huge games, much larger than most of the game we have superhuman performance in, like Go, Poker or Stratego."
---

### December 7, 2026
Based on yesterdays matchup results I tried new submission, and it got totally devasteted at around 800 ELO, where Hydrapple deck is often. After 2 hours I decided to drop the ball and resubmit the same checkpoint, and actually it managed to climb higher. For a second I was afraid that the new submission sucks, but it seems it plays well. It was just unlucky. Based on this submission we will see how much can we match the top players. The previous subs were stagnating at rank 5, and could not move beyond that, so I hope that these new changes will push us higher, but let's see.

### December 6, 2026
I read online about Claude sabotaging AI research, so I thought I would rather have different model review the codebsae to catch these potential mistakes. I started using Gemini after their new models dropped, and I am quite impreseed with them to be honest. Neon managed to found a bug, probably not intentional, but bad nevertheless. Each job started with the same random seed. So the data were skewed quite a lot based on this random seed. So I fxed it, and hopefully the training will recover from this.

Besides that I am now alternating between the search imitation and the top player imitation and the full training, and it seems it is going well, the net is improving. I will run each deck against each other in matchup to see whether we find some new decks that will be performing well. Ther eare already 84 decks in the training, so it seems just these matchups will take rouglhy 20 hours. I need to somehow control it, like not using some decks in these evaluations.

### December 4, 2026
The search imitation is much more impressive than the top player imitation, because unlike the top-player imitation, this does not break performance against the fixed checkpoint, but it truly flattens the strategy. I tried only 2.5k iterations, so with magnet 3e-4, these changes will not stick that much, but I am already sure I will run another one, because after few round the search imitation ended, the performance again grew up by roughly 1% against fixed checkpoint, which is better than the previous 50k iterations

### December 3, 2026
I was not able to close the gap. I decided to try a different thing. With so much training the strategy becomes less and less flat, and some actions the other top players play, I give less than 0.1%. So sampling this action is basically impossible, even after long imitation, te probability may rise up to only 1%, which is honestly not much. 

I decided to try this thing to flatten the policy. Try each action in the decision and check whether the q-valued improved or not, and if it did we should play this action more. I would go around this by: Generate these one-step look-ahead values offline from the latest checkpoint and then use this to do something like an MMD update, with those Q-values we would find. This would flatten the policy, but only in those decisions that are truly the good ones. Generating this data takes quite  alot of time so I will have results tommorow, but I like this idea of using search, without actually using search, because the training search would slow down training too much. Also generating the Q-values can be done on CPU, so I can parallelize well.

### December 2, 2026
The gains are again seem to be stagnating. Also the top player is winning 80% of a matchup that we are losing 80%. So his deck clearly plays better there. But I am not sure what is the problem, I am imitating him, I am learning that matchup, yet we do not seem to be improving beyond that. I will try to imitate only in this matchup and amp up the ratio of this matchup in training to see whether I can close the gap.

### December 1, 2026
I added pre-filtering to imitation. I was already talking that splitting the loss between the uncapped decision, just effectively decreases learning rate, so I decided to prefilter and use only those data that I do not play with more than 50% probability. Then instead of using hte 50% cap in the training, I will only trian on the actions I do not play as top-1.

I ran the training, and I think this was a failure, the performance significantly dropped (more than after usual imitation). So I will probably go back to the old-way of imitating. Becuase I pruned the data, for some actions it happened that the top action was lowered such that it was not even in top-3, because there was nothing pushing it back up.

### November 30, 2026
It has been quite a long time since any submission, I think v4 is ready for it, so I started the gameplay of each deck against each other. I ahve 29 decks in the training set, which is 1711 unique matchups. This takes qiute a long time, I should think how to decrease it for future, because this is not bearable to scale up.

Unsurprisingly, the decks that are at the top of the ladder are also the decks, that performed bestin these matchups. Is it because they are strongest or because we imitated a lot of them? Hard to say, but I will try new submission to see how it goes. I also decreased when I prune the second action in the distribution. Before I pruned it if it had 8-times smaller probability than the first one, now I went to 5-time smaller.

### November 28. 2026
Increasing the learning rate was the good call, as almost immedietly the network started improving again, I will keep it there for now, maybe later I will decay it lower, but now it seems reasonable. I think that for this specific game, the low learning rate is not really beneficial (contrary to what some docs from previous round suggest). Low learning rate is good if you want to find small differences between probabilities, but here, most of the time, only few actions are good, and their distribution is not really that important. I think that the only reason for mixing here, is that you do not know the opponent's deck. If you would know it's deck (not necessarily cards in hand), then you almost don't need the mixing. But verifying htat is impossible, so 

### November 27, 2026
I just checked the data storage I am using, and it seemsthat roughly 1Tb are ust old checkpoints and another 1Tb are just the data for imitation, so I cleared those slightly to half both of them, but I should be keeping an eye on this.

The gains are stagnating. For the last 2 days, there was no reasonable improvement in the strategy. I am thinking that maybe the 5e-5 learning rate is just too small to do reasonable changes, so I want to try stint with it increased to 2e-4, to see how it goes. 


### November 25, 2026
I am surprised that there are still new decks that are able to reach top, but that is a good thing I guess, because it means there is a lot of potential. The new top player now knshnb is very strong, it alternates between few submissions and consistently he gots top 3, which differs from other top players which have old submissions there.


### November 23, 2026
137k iterations in and the v4 model is now on-par with v3. The magnet loss term is becoming quite small so I am decreasing the learning rate ther eto 3e-4. But besides that I did not do much, it is still alternating between the two phases.

### November 22, 2026
Preparing the imitation data is becoming very long. 1 hour to downlaod replays, 1 hour to build them, 30 minutes to filter them. So if I decide now to do imitation, it takes almost 3 hours before I am able to use it. I decided to do some changes. The replays are downloaded periodically now every day at 3am, so I avoid that one hour. I sped up the build and filter so together they take 20 minutes. This is QoL change, but I am glad for it.

### November 20, 2026
I am experimenting with the imitation, because the problem could be that the learning rate for imitation is just too low. I use 0.1 as a coefficient, but the problem may be that I cap actions which I already play with above 50% probability. This happens with roughly 80% of the actions, and I normlize across whole batch (even the samples that we didn ot train on). So for the uncapped examples, the learning rate is roughly divided by 5. So I tried t push it up to 0.33, to avoid this problem. It seems that it goes closer to the imitation data, which is good, but the validation set sticks to the same negative log likelihood, so it seems more like a overfitting than actual learning of their moves. But I will stick with these higher coefficients for now.

### November 18, 2026
The teacher v3 trainign has ended, the performance of the v4 is roughly ~0.44 win-rate, so it is still worse, but that is to be expected, and it should get better. Since the strategy is not spiky as in later iterations I am alternating between stints where I mirror the top submission for each deck, with our training. I am surprised that even if I push the imitation quite up, it only matches the top action ~70% of the time. Is it because I am having less verbose observations so  I cannot learn those things? I do now know, and I am not sure how to find out, but I will keep continuing this alternating training, and hopefully it will stick eventually. Maybe the problem is that in my training set, their actions do not seem that good, but actually they are (it could be because I use them against different opponents or that I play worse at some other parts)

### November 16, 2026
The training is running, I am now able to do only roughly 15k iterations per day, so the whole training is a bit slow. We are still in the imitation phase, and the strategy seems to be caught up, the critic is still catching up. It is hard to say whether the critic actually helped.

### November 14, 2026
So I started the v4 with the categorical critic. I also decided to do one thing I was afraid of, and that is merging two actions together if they are effectively the same thing. For example if I hold two same cards, instead of having 2 actions, it is just one action. So I started the run and it is going with the first 40k iterations imitating the v3, so let's see how will it go. V3 reached v2 after ~150k iterations, so hopefully v4 will be able to be faster.

### November 13, 2026
I think that maybe I should explore new decks, because having a good deck, gives much more points than playing well bad deck. I found few decks that should serve as counter to top decks and added them the the training, so let's soo whether they will learn something useful.

I am also thinking that myabe I should try v4. I feel like the strategy does generalize well across opponents, but it does not seem it would do much against specific opponents. At the ladder, I am losing heavily some matchups that the best decks win quite often. However, I do not play differently against those decks than to some other, while the other top players do. I just got v3 to be on-par with v2, so I am not sure whether I want to do architectural changes, but I am thinking about categorical critic, which does not predict a V-value, but it uses bins or V-values and then it trains categorical distribution over those. It is still one value, but because of this it is slightly less noisy, and some works say that it leads to better generalization.

### November 12, 2026
I was not a believer, but the v3 is now as strong as v2 even with Dragapult, so we finally reached the point, where v3 is the better for submission. The 14k more iterations for the Dragapult paid off. Surprsingly, even other decks improved their performance which surprised me.

However, I decided to again increase teh weight decay. The 0.01 seem fine, so I pushed it to 0.03 to see how it goes. I will probably not push it much further. Also I found that I did not mask RMS-norms from the weight decay, so some of them almost died. That sucks, I will see whether we can recover it with masking them now, but I do not believe it.

### November 11, 2026
All of the decks seems to be on-par with the v2. Except Dragapult (the most played deck on ladder). So I decided to the a stint where I will run only that deck. After 7k iterations, no significant gain. I will let it run overnight and hopefully there will be some more gains, but I am pretty skeptical about this.

### November 10, 2026
I am thinking that the only way we can truly go to rank 1 in this competition is to construct a really good deck. So far, we do not have this and since I do not know anything about the underlying game, I cannot do it on my own. I thought that having an approach that swaps 2-3 cards in a deck to see how it goes would make sense. But then I realized that in order for this to make a reasonable difference, I would have to run at least few thousand training iterations with the deck. This is probably unreasonable right now. Maybe I could just evaluate the decks without training, but that sounds like unfair comparison for the new deck.

to catch up on v3 vs v2. It is still roughly 48% win-rate, so there is some improvement, but now what I hoped for. I am still running the imitation stints, the training etc, but the gains seem stagnating.

I am not sure whether the worse performance is because of Muon, but I do not think so. Some weights are growing quite high, so I increased weight decay from 0.002 to 0.01. It seems it stopped the weights growing. I think Moonshot AI said that they used weight decay 0.1, which seems excessively high, but they have strong models, so they probably know what they are doing.

### November 8, 2026
The v3 caught to 46% win-rate against v2 quite quickly, but has been stagnating ever since. Even after the 2 more days of training, the win-rate is still at roughly 46%. It does not seem like the network is making some big mistakes, it is just a lot of small tactical mistakes that pile up.

I am quite surprised about it, I thought that the tactical mistakes were because of wrong order based on how I used the v2 multi-select actions, but it seems like that was not the problem. Also I am surprised that the information about opponent deck is basically not used. I really thought that this would be a game-changer, because you adjust your gameplay to the opponent, but it seems like it is not. It is hard for me to tell, whether this is because of the game, or because of the agent.

### November 6, 2026
I am actually surprised that the deck that locally does not perform that well (Dragapult) just rules on ladder. I am now rank 3-4, often switching between me and one other player. The top 2 are still beyond my reach, but I am running v3 now, so maybe it will improve slightly. I was thinking a bit whether the way I store information about opponent's cards I have seen is not just too noisy, because I use single token for that, which seems highly suboptimal. But first I want to see how well v3 goes, before trying v4 with these additional tokens.

Again, I overestimated how much imitation is actually required. Even after roughly 12k iterations, the teacher performance is almost matched (win-rate 46%). I wanted to imitate for 50k iterations, but I changed it to 30k after this observation. Now after 20k iterations I am running the same test, to see how far we psuhed it, but already just from the logs, it seems that the KL divergence from the teacher is increasing, so the new model is diverging from what the old one did, which may both be good or bad news, but I hope for the good news.


### November 5, 2026
I tested newest submission, and for 5 minutes I was number 1 at the ladder by a margin, but that was due to immense luck, not the skill of the bot. After 1 hour I dropped to number 5, and I am not sure whether the model would not fall down a bit more.

The model itself seems to plateau in it's improvements. After 20k iterations, the performance nearly didn't change, so I think the v2 model is almost at it's peak, so I started exploring v3 run.

I think I may have found out why I couldn't mirror the style of the top players. Claude decided that when you need to do 2 actions in order, it will just predict the logits once and after the first action jsut renormalize the probability distribution. I think I do not have to say why this is a bad idea. It always surprises me that Claude seems inhumanely good at some stuff and then it does some stupid mistake like this. Well in v3, I will fix this, and I think this may be the answer to the better performance.

Another 2 changes I am planning for v3 are better history keeping, for example before I just had event that I played energy card, now it also stores which energy card it is and other details. Second change is that I would like to try Muon as optimizer instead of AdamW for the 2d arrays. From some of my earlier experiments in small games, it really did not make a difference, but I would like to test it here, and based on the v2 results, I think that it is worth to do at least one test with it, because I will know in week whether this does something or not.

I will run the v3 training today, I hope that I will manage to catch up to the top teams with this new version, because I do not see much improvements I could do to the bot. Of course I could focus on single deck instead of the general model I use. But I still do not want to do that.

### November 4, 2026
Back at work again. However, the results are not very pleasing, because I expected the new model to gain ~150 ELO on the ladder to keep us with the top 3 teams, but it seems we gained only roughly ~50, so it is improvement, but it still keeps up in the 5-10 top teams range and not beyond that.

I have focused on the top Dragapult deck on the ladder. The play of this deck is substantially different from our. He often attacks sooner, he always draw card before acting etc. It does not matter how much imitation I do on this playstyle, my model just does not want to learn this. I am not sure what is holding it back, the values of those two actions are roughly similar, so if you add the imtiation push it should force the net to adopt this playstyle. But this is not happening, the net only overfits on the provided data.

I tried a bold run, which used 50% Dragapult deck and it was also pushed with the imitation loss only on that one deck. I thought that this would push the strategy to adopt the playstyle. But it still does not. I would understand if the playstyle was only slightly better, but the guy has 300 more ELO, so it is not like the different actions are a small mistake, quite the contrary.

### November 2, 2026
I am travelling, so I am just submitting jobs to the cluster. I am using 4 hour jobs, to keep high priority. The training is going well. Surprisingly, The mirror matchups of version 2 against version 1 have roughly 55% win-rate. So Day 3 and I am already surpassing the version 1. Also some of the decks (like the decks we imitated from the top players), have increased their win-rate against the meta decks from 30% to 70%, which is crazy in my opinion. I will keep the training going while I am travelling and then I will try to submit the most recent model version and hopefully I will be able to reach top 3.

### November 1, 2026
The Deck encoder in the new model also started collapsing, the weights were growing too much. It seems that it is caused because the gradient flows through the deck encoder from all the decision, so the gradients are pushed in one direction quite a lot and gradually the value was growing too much. Since we can precompute the embedding of all decks before hand, I tried to subtract the mean of this embedding from the trained embeddings during loss computation, such that the encoder will learn only the difference between the decks and not push them all. This seems to fix it, so the encoder did not start creeping up.

Also I ran one of the checkpoints against the v1 model. I was surprised that second day of the training, the version 2 manages to perform as well as v1. I thought this would take at least week. I hope these gains will continue. If I decide to go for version 3, then this is a nice information to have, because I do not need to train the model for month, but week could be enough.

### October 31, 2026
I have decided to finally start training of the second version, such that I will avoid some of the problems from the gradual design I used before. For example the opponent prior from the Bo3 matches was not used much (the RMS was 0.04). I can also fix some of the problems that happened from vibe-coding, like having ReLU in the policy head. I do not know why the Claude used GeLU as I wanted everywhere but this is the only place it used the ReLU.

For version 2, I opted to those changes: Instead of using just deck encoder to encode information about the deck, I will also use token for each card type, which was used by No.1 player in the last competition round. I will add tokens for the opponent prior and deck encoder, such that we hopefully use more information out of it. I will also use GLU as activation, RMS Norm instead of Layer Norm, bfloat16. The model is overall bigger, the embedding dimension for the old was 256 and the transformer used 4 heads with depth 4, now we use 384 for embedding and 6 heads with depth 6. Also we expanded the history slightly, now there are 24 tokens that specify 24 last actions.

For the training I decided to use the v1 model as a teacher, where for 40k iterations, it will trian both actor and critic to be followed with cosine schedule. Surprisingly, because we use bfloat16 and I decided to drop the PPO 2 iterations on the same batch (now I use just one), the speed decreased only roughly by 30% even if the model is much bigger. Also I use imitation with small coefficient to learn even the good actions from the ladder opponents.

### October 29, 2026
I think, I found my new main deck. I managed to be third for an hour, but then I dropped to 5th place. The long stretch imitations are helping to still get the gains, but still roughly 10% of actions are played with less than 5% probability in my model. I am not sure whether this is because the actions are bad, or because our continuation is poor. Based on critic, it seems that their actions are roughly as good as our, yet the network does not stick to play it.

### October 27, 2026
It seems that the imitation was pushing some logits too high, so I added that when the probability of the action is greater than 50%, you do not train on it. The imitation does not work as I expected. The actions we want to play are pushed to be played much more, while the actions we almost do not play, do not really improve.

It seems that ladder meta has slightly changed and the deck I was using as my main does not perform well against the top decks anymore, so I decided to change which decks I play. Still, my model does not play the most popular deck as good as the other players. Not sure whether I can do something about that within this run, since the imitation helps only slightly and when the full RL resumes, the gains are quickly lost.

I tried to increase the window for the imitation. Before I used 5k rounds, now I am using 15k. Since I use 1e-4 as update of the magnet, these 15k should force even the magent to be improved from the imitation. Based on the first run this seems to happen, but some gains are still being lost.

### October 25, 2026
The competition is getting more difficult. It seems that some of the top teams have performance better than my method. This forced me to find whether there are not some dead weights or other problems with the training. Few things are correct like Card embedding, or how we use the information about the opponent in future rounds. But surprsingly Deck encoder, which takes all the cards and encodes them to two tokesn completely diverged in two different ways. Both tokens it produced were identical, and they were same regardless of the used deck. This forced me to completely change the encoder and plug it back in. But the same thing was still happening and the LayerNorm was masking this problem. So the second fix added residual connection that bypasses the LayerNorm and it seems that the encoder is now training properly. It was not that important as we stored the information about our deck at several different places, but hopefully this would help to distinguish performance between vastly different decks.

I am still running few imitations daily to make more variable gameplay. My network does not seem to know how to stall, it often tries to play while it can, which is not ideal against some type of opponents. I hope that the imitation is helping to show the network that some of these decisions are still reasonable and it should be less aggressive in a way. 

I did quite a lot imitation on two specific players. The top player, which wins even matchups where he is not favorable and player who is using combo deck. Both of those playstyles are vastly different from my model, so I would like to teach the network to be slightly more aware of those playstyles and mix the into it's play.

For the next submission I will try to use top-3 actions instead of top-2. I think the model has sufficiently trained such that the third action will not be noise, but it may promote this different gameplay I am seeking. Maybe I should also try top-1 again, to see whether it is better.

### October 22, 2026
It is always painful to have a new upload, when the previous submission was performing so good. I had 1227 ELO, was 5th at the leaderboard and I have decided to reupload it. Then it's quite devastating when the new submission does not reach the same heights, and that seems what is going on now, where one submission is at around 1100 ELO and second only 970 ELO. I am not sure whether I like the approach they use to score models. If you are lucky early on it pushes you to very good positions and then it is hard to fall-off, and vice versa. But I will give the model some time to settle down, maybe the bad luck will wear off, as the first submission was stuck at around 1000 and managed to climb to 1100 and similarly the second was stuck at around 800, but slowly crawled up.

It is interesting to see that the model learnt quite well how to play a deck, but it did not really distinguish opponents, so against decks that force you to overdraw, it was losing by that a lot. But with additional training the network seems to be learning counterplay to this and when matched against such decks, it tries to play less ccards. I think this is partially because of the imitation learning, which showed this control decks how to play the game and now it is up to the others to counter it.

I am already thinking about the big model training. Maybe it is not good idea to push it's size too much. Also I am still not decided whether to add some identity weights to the current model, or whether to start training from scratch. I can see pros and cons of both. The biggest con of new training is the resources required. So maybe I should not push the model size too much for that, because that slows down the training. I already know from previous experiments that when I used the biggest model, it was roughly 4-times slower.

After a bit of thinking, I will start a new run, I think that having a clean model from the start is better than trying to somehow force the model to learn more things in the same fashion. Some things that I know I will do is doubling the depth and doubling the embedding size. I have used 256-dim embedding and only depth 4. I believe it will be sufficient. I still want to do couple of days with the imitation/RL loop until I switch to this new model. Right nwo the submissions I submitted earlier are around 1200 and 1100 ELO. I think the fact tha the models are growers not a showers is a good sign for the final evaluation.


### October 21, 2026
Even if you cannot transfer any knowledge between runs, you are always playing Bo3 matches, and you can transfer between individual matchups. So I added tracker which keeps which cards of the opponent we observed in previous rounds and add this to our observation for subsequent runs. And I resumed the training. I am not sure whether it does something, as the improvements are not very noticeable, but if others don't do this, it can give me an edge, especially in the first round. When I start the next training on the larger model, I think this will be more important than now, because now the network is well trained and this gate is more like a support than actually changing something, but maybe the gradient descent will do its magic.

Since getting reasonable estimate for the quality of your deck in top 10 is so long now, I decided to always submit two different submissions with the same checkpoint to see how it goes. I started to play one deck that counters strong decks, but loses to the ~900 ELO decks. One submission went great and it sits at around 1200 ELO, second is stuck at around ~950. I think it is only luck-based, the first submission had lucky matchups and then the mid-range decks were not encountered at all and now it is only matched to the strong decks, while the second needs to go through those mid-decks which are not favorable matchups.

Since the value function is already trained pretty well, I increased the GAE lambda, which means that the episode reward influences strategy more. Not sure whether it was a good idea, but since the lambda introduces bias, this should remove part of it. I am thinking whether for the large model I shouldn't also train the Q-value function. I am not sure how to use it, but just having it could be beneficial.

I will continue the sequence: training, then imitation on new good traces, then again training, until I think of some another improvement. I think I could try deck-buidling now, since I already have pretty good gameplay, so learning to play with/against other cards is important I believe, because now I have to rely on the stuff I download from ladder replays.

Also as a sidenote, I was doing ICLR reviews and I gotta say, the papers sucked. But I mean like they really sucked, I do not recall having such a bad batch of papers before, I understand that people are generating large parts (or whole papers) with LLMs, but I would assume that if you read it and don't understand what is going on, you would just not submit it to conference. Rant over.

### October 20, 2026
I am steadily in top 10 and my ELO is ~1150, but I can't seem to catch to the top ~5 decks. Not sure why, they do not seem to do something special, it is just I do not perform well against them. Maybe it is just the decks I use that are not good in those matchups. Overall choosing the right deck is quite complicated, because you need three things: Right decks, right mixture, right luck. And the submissions can vary quite a lot with the same network just based on this.

Since last time I tried to change the training. I no longer train uniform mixture of decks, but I first splitted it into two parts: 30% uniform random deck, 70% the ladder decks with the used proportions. Then I changed it to: 30% unfirom, 35% only top ladder submissions, 35% our submissions mixture. Then I added some decks and the uniform was becoming too few, so I instead treat uniform this way: Select archetype, then select in that archetype. This removes the bias of playing good decks too often, but sometimes it reverts back to worse decks.

I wanted to measure at Kaggle which decks I encoutner and adjust my deck distribution accordingly. However, you cannot keep any state, so this is off-limit. I think that if I used this and others won't, I would dominate the ladder, because others are not even mixing between several decks. But at least this allowed me to get some more data from Kaggle and I noticed that my deck performs much worse in some scenarios. So I decided to add some imitation learning trajectories to the training data for couple of iterations. And some decks that we played awfully improved quite a lot (especially some combo-decks). This does not mean we are playing them exceptionally well, but well enough is good for me, becuase we do not want the decks to suck.

The cluster is busy lately, some people are submitting 100 jobs to the same queue I use (which have just 24 GPUs), and I do not know why, but their priority is still intact, so I am waiting in a queue quite a lot, which sucks, but at least it makes me better organize my jobs, for example submitting multiple of them with dependencies, such that they build SLURM priority without actually running. I will try to register at Metacentrum again, which could give me some more GPUs, which I probably won't use for this project, but I can at least do something different without messing with my priority on our cluster.


### October 18, 2026
I tried few different things in the last 2 days. I tried the matrix-game of all decks we use. It was not good idea, because our deck-pool does not really reflect the actual ladder, so our combination was not playing very well against aggresive decks, which are not at the top of the ladder, but they are pretty strong. So I had to try limit one of the players in the game such that it only uses the ladder games. This pushed me into top ~20, but still quite far from the top submissions.

I started relying a bit more on data from ladder than before. I mean that I use the statistics about the decks of top players to estimate which deck should I run. This helps quite a lot, as I orient towards the stronger decks. I mixed across 3 decks, but found out that mixing amongst two decks is sufficient. It is funny that at the ladder different "bands" contain different decks that you would like to counter, so ~900 decks are countered by completely different decks that those at ~1100, which are different form top 3 decks. It is part of the rules, but I feel it's almost cheating when the top decks are never matched to the weaker decks that directly counter them, because now when you try the same deck, even with better network, you can't get near them. Well, that's just the name of the game, it only means we need to do better.

Then I had to fix some observation problems, where for example we couldn't distinguish if we had the same 2 pokemons in the battlefield. Then we couldn't distinguish between them which sucked. This taught me new thing, because usually I would have to restart the training, but after several days, you do not want to do that, but you can initialize the weights such such that they produce identity and do not change the model at all. It probably limits how much you reuse these new features, but just the fact that this works is great, because we do not need to retrain the model from scratch and we can just use the trained checkpoints. 

Also one funny thing happened, I asked Claude whether it can find some obvious tactical mistakes and it was like: Yes of course there are tactical mistakes, and are easily fixable by rule. I added the rule and performance dropped. So I asked again what happened and it was like: Yeah, it is sometimes good not to do this for which we added rule. Another reason why trusting Claude with everythin may be a bad idea.


### October 16, 2026
I had to resume the training couple  of times, because I found some problems with observations, I found a problem that some decks were just stalling if they couldn't win to get a draw, I added few more decks from the ladder. I was talking about mixing between decks, I created a simpler version first, which only matches all the decks in head-to-head (I use 31 decks now) and constructs a matrix game out of it. Then I use this distribution to mix between the decks in the gameplay. It adds variance but I believe that mixing the decks is correct appraoch, because you can never counter everyone. For the first try I just made the whole matrix game and the ELO right now is ~900 with placement 81/386, which is better, but quite far from the top decks, which right now sit at around 1300.

In new version I am planning two things. I will compare all decks, but only against those that are actually used at the ladder, such that the final strategy is not trying to be defensive against some decks that are not actually played. Second is that I tried to use greedy action selection in the last submission (instead of the top 2 actions), and the performance seems on-par. I thought it would be better, so this is interesting observation. For the next submission, I will again try the greedy action submission, but with the changed matrix game and the submission following that will use the top 2 actions again. In Heads-to-heads those two setting are on-par, but there would probably be quite a lot of variance from the bad decks (since those are still selected uniformly).

One experiment I tried was to force logits not to have too big of a difference, because when this happens, some actions just die and are never explored. It took roughly 500 iterations before it completely broke the training, which surprised me. I am not sure what is the problem, because it does not seem like that should break anything, you just stop gradient for some exmaples. But I did not bother exploring further and just stopped it. I will be doing distilattion run for larger model, and I will try to ensure that the logits are not too small in that distillation, but I think it does not matter for this first training run.

### October 14, 2026
I submitted the checkpoint that was training overnight, which did roughly 33k iterations. It is still not that much, but the placement is now 169/360, with ELO ~700. When you upload the new run you start at 600 ELO, so this is already better than that, but still there is a long route to go. It seems that the entropy in the training is not going down that much (it starts at ~1.5 and it went to ~1.35). However, I attribute this to insufficient training.

I think the next step, when the model learns to play pretty well, is to train a network that will learn how to mix over the decks. Right now I just select randomly from the pool of 19 decks. I am quite sure that some of the decks I used are not that good, so the large portion of the lost games in the evaluation is just that I get unlucky deck.


### October 13, 2026
The performance does not seem to get much better even with increased train-time. I simply reused hyperparameters and setting from the Poker experiments. But in Poker I could run 1000 training iterations a minute. Now I do the same in tens of minutes, so the hyperparameters do not directly translate. When I tried to upload to kaggle the previous run with the large model, quite unsurprisingly it sucked pretty bad. I ended up at place 335/343, and based on some evaluation it played as random player. I was actually surprised that there were worse players then this.

I changed that I am not playing with single decks, but I picked 19 archetypes that are popular in PTCG. One might think that using a single deck is sufficient. But if you want to be robust against other decks, you need to do selfplay against other decks. Another hyperparameter change is that I start with target network to have update_rate 1 and gradually I decrease it. I do this, because at the beginning I want to train both the fast and target values (and since they influence each other, it makes sense to pretrain them both). Also when I am evaluating I am using just top 2 actions. I might increase it after better runs. After running the training for 1 hour, you immedietly get better than the random player. I trained couple more hours and submitted the bot. Now I got to place 259/349. That's better, still not quite there, but the training is still improving. Even if I can be quite sure this will not be the best model I can get, maybe I can use it to kickstart other training, to atleast pretrain the critic, because that can take quite a long time.


### October 12, 2026
I have a first run which finished. And it was awful. I scaled the model to be as big as submission allows, which is 10-layer transformer. And the training is painfully slow. I mean 1000 iterations took 2 hours, which is pretty bad. Even with all the speed-ups I have made to the collection part, the main bottleneck is the GPU part. I really appreciate the LLMs more now, because the fact that they can serve millions of users at the same time incredibly fast is very impressive. I have a problem training single model.

It is not surprising that with such a few iterations the gameplay was basically random, so I moved on to decrease the model size and removing the deck-building part. This makes the whole training much quicker and better. I will run it overnight again to see how it goes.

### October 10, 2026
I am working on an implementation, and the game is more complicated than I thought. Mainly because the legal actions differ quite substantially between states. God bless transformers, because this allows me to have actions as tokens, and then predict just single logit for each token, which will then be used for the final probability distribution. I feel like I am overcomplicating the implementation, I hope it will not be a big mess. I think that having knowledge on how the game actually plays would allow me to drop unnecessary information and make everything faster, but I will skip that for now, and see how it goes first.



### October 8, 2026 
Kaggle introduced a challenge where teams should train AI models in Pokemon TCG and then match them against each other. It uses limit pool of cards (roughly 1400) and you are pretty free to do whatever with it. The same competition was already running before, but I did not attend, because I noticed too late, which made me quite sad. Luckily now I caught it at the beginning so I have plenty of time to figure something out. I think I have quite a lot of knowledge about how to train RL to play large games, so I am looking forward to work on this project. My approach would be similar to that of Ataraxos from Sam Sokota (https://www.nature.com/articles/s41586-026-11036-y), whom I have met couple of times, especially during my time at CMU. I will not just redo the Ataraxos as I do not like some decisions he made. But I have started with creating few default things that you would need to do, including V-trace, PPO, MMD etc. 

For my design I decided to split the training into two phases that will alternate. The first part is a single player problem of constructing the deck, second is multiplayer problem of playing well. So I created some initial implementation and I want to profile it on GPU to see what is the bottleneck. I would like to have everything running on GPU, but I am not sure whether there are substantial gains from that. Of course, this is one thing I want to test. I am not sure how difficult logic the Pokemon TCG performs, I know that logic of Hearthstone, which is also TCG, is very complicated and doing it on GPU in Jax, will probably be even slower than doing it in the C++ provided by the competition authors. Also the limit size for the models is ~200Mb, meaning I cannot train crazy large model just to avoid the bottleneck of the CPU-GPU transfer. Maybe I could ask Claude to redo the logic into CUDA, but I am not sure whether this is a good idea.
