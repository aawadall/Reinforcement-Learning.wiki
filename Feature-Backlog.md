## Feature 001 - Agent's Skill Set
An agent's skill set, is a collection of Action objects owned by an Agent object. Each individual action has a unique Interact() or Invoke() method that would behave differently.
Similar to a Policy object owned by an agent; A SkillSet object evolves throughout the simulation/interaction session.

We can define the following methods as a start:
1. Constructor, with minimal set of actions
1. LearnSkill(), a method to add a new Action to the set of skills an agent can invoke
1. Invoke(int idx), a method that will invoke the Action object with index idx

in addition to typical getters and setters required to access the following attributes:
1. Action[] _actions
1. number of skills
1. _actions[idx], individual action details 
