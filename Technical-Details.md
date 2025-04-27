# Technical Details of Eureka

## Reward Function Structure

Eureka-generated reward functions typically follow this structure:

```python
def compute_reward(obs, actions, next_obs, info):
    # Extract relevant state information
    current_state = extract_state_features(obs)
    next_state = extract_state_features(next_obs)
    
    # Calculate primary goal progress
    goal_progress = calculate_goal_progress(current_state, next_state)
    
    # Calculate auxiliary rewards
    energy_efficiency = calculate_energy_efficiency(actions)
    smoothness = calculate_smoothness(actions)
    
    # Combine reward components
    total_reward = (
        w1 * goal_progress + 
        w2 * energy_efficiency + 
        w3 * smoothness
    )
    
    return total_reward
LLM Prompting Strategy
Eureka uses a multi-stage prompting strategy:

Base Prompt: Includes task description, environment details, and available observations/actions
Examples: Provides examples of well-structured reward functions (optional)
Constraints: Specifies any constraints on reward design
Self-Improvement Prompt: Asks the LLM to critique and improve its own reward function

Self-Improvement Process
The self-improvement process involves:

Critique: The LLM analyzes potential issues with the current reward function
Ideation: Generating ideas for improvement
Implementation: Creating an improved version
Iteration: Repeating until convergence or reaching a maximum iteration count

Evaluation Methodology
Eureka evaluates reward functions using:

Policy Performance: Training policies using different rewards and comparing performance
Trajectory Analysis: Analyzing behavioral characteristics of resulting policies
Robustness Testing: Testing performance under variations in environment conditions

Implementation Details
Code Structure
The core components of the Eureka implementation are:

reward_generator.py: Handles LLM interaction for reward generation
reward_evaluator.py: Evaluates reward function performance
iterative_improver.py: Manages the self-improvement process
policy_trainer.py: Trains policies using generated rewards

Dependencies

An LLM with strong code generation capabilities (e.g., GPT-4)
A reinforcement learning framework (e.g., Stable Baselines3)
Environment simulators for the target domains
