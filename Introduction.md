With those wiki pages, I hoop to help you with your basic questions. Before opening an issue on GitHub read this wiki pages and search in older or closed issues.

## What is Made I.T.?
Made I.T. is a Belgian based digital agency focused on IT. At Made I.T. we build websites, communication and marketing campaigns, mobile apps, manage social media, build software, ...

## Why a vesta Fork?
Made I.T. not only build websites, we also host websites. Before Tjebbe Lievens (the owner of Made I.T.) started the Made I.T. company, he was already helping the vesta community. In those few years of helping the vesta community by fixing bugs, implementing features, helping users on the forum, ... There were some struggles. Because there is no business behind VestaCP there is nobody full-time or part-time working on it. New versions take some months or a year. Vesta is a really good product, but the owners do not have enough time. Tjebbe and some other developers got access to the vesta repo so they can help with merging pull requests, implementing new features directly in the vesta master branch. In the hope that it would be easier to release good new versions. But it isn't going as we hoped. Tjebbe has a lot of ideas to build in the control panel so created a soft fork.

This fork is compatible with the original vesta version. All commits of vesta are synced to the Made I.T. version of Vesta. Made I.T. only add additional features and improvements with the idea to make it later possible to merge some of the features to the mean vesta version. With this fork of Vesta, we made it possible to build releases on our own schedule to roll out to our production web hosting servers.

## Will this fork always be compatible?
Probably not. I all depend on the speed of the official vesta version. If they implement new features fast enough, then we don't create the feature on this fork. If they implement features that are already in the Made I.T. version of vesta it will conflict, at that point, we need to make a decision. 

## Is it easy to migrate from vesta to vesta by Made I.T.?
Currently yes. The sources are mostly equal, so restore a vesta backup on our vesta might work, but is not tested. It this moment there are no plans to create upgrade or migration scripts. Maybe later when there is more interest in it we can make that. 