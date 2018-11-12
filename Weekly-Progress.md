### Week 1: 25th October 2018 - 5th November 2018
- Reading about [TCP Reno](https://intronetworks.cs.luc.edu/current/html/reno.html). 
- Paper reading of TCP Westwood: Bandwidth Estimation for Enhanced Transport over Wireless Links.
- Understanding how the TCP Westwood code works in linux and ns3. 

### Week 1: 27 October 2018 - 29 October 2018
- Installed ns3 and DCE.

### Week 2: 30 October 2018 - 08 November 2018
- Ran the dumbbell topology in TCP Westwood on linux and ns3 stack.
- We obtained the graph(congestion window and queue size) for both the stacks.<br>
#### Detailed work:-<br>
- We made some changes in the dumbbell topology for the TCP westwood for both linux and ns3 stack.We got the individual graph for both ns3 and linux stack.<br>
- We obtained the congestion window graph for all the five nodes of the dumbbell topology.<br>
- We also obtained the queue size graph(Number of packets in a queue at time t1,t2 seconds) for the first router where all the send requests are coming from the nodes of our topology.<br>
- Now for comparing congestion window graph for all the five sender nodes  simultaneously(for linux ans ns3) we made changes in .plotme file and merge both the graphs and displayed it using gnuplot.<br>
#### Results we got:-<br>
- The graphs we got for linux and ns3 were somewhat similar but not totally.
#### Work to be done this week:-<br>
- Currently we are understanding the tcp westwood code for both linux and ns3.<br>
- We are finding out the parameters which are affecting the congestion graphs in both ns3 and linux.<br>

### Week 2: 9 November 2018 - 12 November 2018
- We tried to plot a graph by changing the value of alpha in NS3 to 0.875 as linux code uses 0.875 as it's alpha value. We got no change in the graph for the topology in ns3. But when we changed the alpha of linux from 0.875 to 0.9 there we got change in the graph for the topology in linux.
- Discussion on paper, We found out that alpha (which is time varying coefficient at a particular tk) is hardcoded in both NS3 and LINUX. But from research paper we concluded that alpha should change dynamically i.e. it should be dependent on delta t. There is a lot of confusion on that.
- Changed value of alpha in linux to 0.9 and build the gfc-dumbell to see changes in graph as ns3 implementation has alpha value set to 0.875 got no difference in graph for 20sec. 
<br> <h4> Congestion Window </h4>
![Congestion Window](https://user-images.githubusercontent.com/37220320/48315296-4fe82a00-e5fa-11e8-97f8-b300946f2131.png)
- Changed value of alpha in ns3 to 0.875 and build the gfc-dumbell to see changes in graph as linux implementation has alpha value set to 0.875 got no difference in graph for 20sec. 
<br> <h4> Congestion Window </h4>
![Congestion Window](https://user-images.githubusercontent.com/37220320/48315292-48288580-e5fa-11e8-9ee5-c794a94e75a0.png)
- When FACK, SACK, DSACK, ECN was disabled we got very rigourous graph that was not at all matching.
<br> <h4> Congestion Window </h4>
![Congestion Window](https://user-images.githubusercontent.com/37220320/48315543-b6bb1280-e5fd-11e8-93db-7402ab8b1152.png)
- We tried to make some changes in tcp-westwood linux code and tried to make it similar to what was written in ns3 i.e. we applied filter on bandwidth in linux only one time and then we build that code and got the same result, only change was graph was less continuous than previous graph
- When SACK, ECN is enabled and FACK, DSACK is disabled and increased the simulation for 50 secs, we got graph with similar patterns.
- When we again disabled ECN, we got the same graph as ECN is not required in TCP westwood. So whether ECN was enabled or disabled we got the same graph. AS ECN take help from inbetween routers but tcp westwood uses end to end sender side modification for congestion control. 
<br> <h4> Congestion Window </h4>
    ![congection window](https://user-images.githubusercontent.com/37220320/48315142-858c1380-e5f8-11e8-9594-6381b611f844.png)
<br> <h4> Queue Size </h4>
    ![Queue size](https://user-images.githubusercontent.com/37220320/48315158-bf5d1a00-e5f8-11e8-940b-f884af04280a.png)
 

***
