_Most teams use **Linear scales…** But, those who use Fibonacci scales tend to have better analytics_

## The Golden Rules (TLDR) 
* Whatever you are working on must have a story in Github set to In Progress. 
* All In Progress stories must be pointed (ie story must be pointed before you move it to In Progress.
* Do no move any stories out of backlog (or no-status) yourself. 

## Commonwealth Development Process
* We are "doing" Agile, as we say. We have not said we are following either scrum or XP. 
* We do have team standups on Tuesdays (12:00 ET) and Thursdays (13:00 ET). 
* Slack nag bot runs every day asking for your update in Slack, don't fall for it. 
* Daily standups have not been ruled out, but 2 days/week currently serving its purpose. 
* Please try not to have multiple stories In Progress at the same time. (Work on one thing to completion; if blocked add `blocked` label and then move on to next item.) TBC: If you have multiple stories under In Progress, all but 1 should have blocker label added.  

## How to use / **How we use** Github / Pull Requests
1. When you start working on a ticket move it to in progress (Seems obvious but you'd be surprised) 
1. Always make sure issue has point label when you start it. (Or, to avoid race conditions, before you start it.)
1. The associated branch name should be the Github issue number, prepended to your name and followed by the title slug. 
1. When you create PR, add issue # to PR (under development) which should automagically move your card on the board (as well as other useful side effects.) 
1. NB. If you do not link to the issue your PR closes, the automation system will convert your PR to a draft. There is of course an easy solution for that; link your PR to the in-progress issue it closes. 


## Story Point Estimation
1. We use fibonacci points. (Not "Chakra" points.) 
1. Stories of any point value ***may*** be broken out into subtasks.
1. Stories of more than 3 points ***must*** be broken out into subtasks.
1. Please add point estimations to your stories before moving them to In Progress. 
1. Better if you can have all your Teed Up stories estimated. 
1. When you complete the work* if original estimation was off, do not mutate it in place. Instead, add the correct estimation as a comment to the issue with a short explanation. 

## Blockers
A story is not considered to be blocked unless it is marked as such. So the statement  “so-and-so is blocked on x” is nonsensical if the issue doesn’t have the blocked label. One reason for this is that in the majority of cases, it’s not that the developer is blocked and the story just wasn’t updated, but rather work is not actually blocked, but rather someone mistakenly believes work is blocked owing to a miscommunication. 

## Standup 
- Standups are currently M, T (12:00 ET) & Th (13:00) for 15 minutes, followed by the optional parking lot if there are items that need to be discussed. 
- Please make sure all your stories are up to date before standup and have the correct status. 
- Remember to associate any PRs your submit with the story it closes (and automation will do the rest) 
- Please make sure you have your camera on during our short standup 

## Fibonacci Points
NB. Points != Time! Points are an estimate of complexity, not time. Having said that, complexity may roughly map to time, IF there are no other dependencies:
* 1 point ~= 1-2 hour task (extra small t-shirt)
* 2 points ~= 1/2 day task (small t-shirt) 
* 3 points ~= all day task (medium t-shirt)
* 5 points ~= multiple day task (large t-shirt) 
* 8 points ~= 1 sprint / 1 week task (XL t-shirt) 
* 13 points ~= more than a single sprint (XXL t-shirt) 

## Friday Deployments
### We do not deploy late on Fridays. 
- Agile Release Trains (aka ART, from SAFe5) run 5 days a week, M-F. Stories are merged into Master daily, which automatically pushes it to our Beta (QA) server. This happens on an ad hoc basis, as PRs are approved, once the previous release on Beta ships, which generally is the following morning, and then we generally have a working session mid-afternoon (aka "PR Party") to make sure everything shippable is included in the daily release. 
- Daily releases, including all merged PRs, are pushed to Beta during the work day on an ad hoc basis, and then each afternoon we also have a working session (aka "PR Party") to insure everything that is ready for QA goes out. 
- Engineering is responsible for informing Product that release on Beta is ready for QA. Effectively, this means everything that is ready for QA that day has been deployed to Beta. 
- Currently, Product team is responsible for QA'ing the day's release on Beta before the following morning. We have an open position for a QA Engineer who will be taking on this work as well as executing the automation plan. 
- Common ships maintenance releases 4-5 days a week. Mon-Thurs we ship to Production once we have QA approval (assumed to be 1st thing in the morning.) For Friday deployments only, this means if QA has been approved by 1300 ET on Friday, we ship the release, otherwise we don't ship that release until Monday-- which means it may also have additional features merged in on (Fearless) Friday. 