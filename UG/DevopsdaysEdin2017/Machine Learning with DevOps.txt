Using Machine Learning to Optimise Devops Practices - Peter Varhol

What is machine learning?
How is it applied to DevOps?
Challenges in training these systems?
What constitutes an issue?

Machine Learning-Adjustive algorithms (feedback) that builds a model based on real-life observation

Fixed systems- algorithms do no adjust once deployed
Adaptive- algorithms continually adjust to new data (Bayesian?)
Usually part of a larger system

Adaptive Systems:
Airline pricing
Ticket prices change three times a day based on demand
Optimise filling the plane vs filling the seats with high price as possible seats.
Weird outcomes- Cost less to go rather/ Cost less later/earlier

Ecommerce systems
Recommendations try to discern what else you might want
Can I get you to spend more

Why use adaptive systems?
Right answer varies over time

Fixed systems:
Transportation:
Self-driving cars
Aircraft/drones
Ecommerce:
Medical Diagnostic systems

Why use fixed systems?
Problem domain static, expectations remain constant

DevOps Practices Generate Data
During development- agile metrics, JIRA issues, test case metrics
During CI- system test metrics
During CD- quality metrics
After deployment- Availability + performance, Usage log files

Problem with data?
Too much + too detailed!
Too spread out- different systems, log files etc.
Set thresholds rather than analyse data- therefore not actually *using* data

Focus on monitoring
Ongoing data on availability + performance
Monitoring takes the back end of devops: Identifying unhealthy trends, diagnoses failures + poor performance
Recommends action
Fixed or adaptive depends on your goals
Developing heuristics/ rules of thumb
Fix root cause vs symptoms
Predict future events?
Are we going to fail? How will we perform with traffic surges?
Past events

Methods
Neural Networks
Involves training with known inputs + known outputs
Algorithm adjusts to converge on desired state

Genetic Algorithms
Use principle of natural selection
Create range of possible solution
Try out each of them
Combine 2 best solutions

Devops has dara tha can be used to train neural networks

Decisions are complex:
Why is CPU maxed/ disk full?

How good are decisions
Expert vs machine

Machine learning doesnt fix anything but helps us narrow down issue and identify root cause

Intelligent systems are sometimes wrong!
The problem domain is ambiguous
No single right answer
Close enough is good
To machine learning, all events are equal
You need the human in the loop!
Monitoring is low-lying fruit but other data-driven processes can also benefit
Are we looking at the right data?!