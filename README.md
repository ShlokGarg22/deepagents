Here we will code a deep agent


Before that i will tell you abour agents
1)Basic Agent :- It is like a llm you have equiped it with an API
![alt text](image-1.png)

But in this there are problems like it wont be able to handle complex queries like those queries which had to be broken down to get the output , No explicit planning , Limited Context Retention
2)ReAct Agent  :- it can be said an extened version of like what agent here the llm has many tools it can now get the output from the tool read it and then maybe if need give to other tools to get to the output  
![alt text](image.png)

Still here is not proper planning and no deep thinking but this type of agent can handle simple task with ease

Deep Agents :- in these agents there is proper planning , reasoning and all 

![alt text](image-2.png)
in the let you want a travel plan for you trip to goa 
1)planning will be done like its more like todo list 
2)subagents will get a todo they will each do their task
3)each agent , subagent would have a proper system prompt like what will they act as maybe what will they do , what is there work and all those
4)file system it more like want to say these agent and subagents will have a memoery may be shared or seperate depends 

so we will be creating a deep agent using deepagent library like i have imported it , it is designed in such a way that it can help you like gert similar power as claude code gives you


so whats the differnce like we are use deepagents and claude code behind the door uses claude agent sdk

