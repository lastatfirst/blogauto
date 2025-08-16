## current thoughts/results from the experiments on autorl

autorl= rl without providing any labelled data for the grpo to train on, instead evaluations are done by another llm model, RULER generates its scores between 0 and 1, gives feedback and then the base model is trained again to improve its abilities

for these purposes we used ART(agentic reinforcement trainer) by openpipe for RLAIF(reinforcement learning from AI feedback).

the main goal here is to not find "excellent" or "well made" labelled datasets on which we can perform RL but to give a solid and structured prompt for the judge to train the model well. 

the standard in RULER evals 

### a classic case of misalignment 
while running ruler evals on the base model with hermes as judge we get a marginally better score matrix mostly due to it accepting  
<hr>


side note1- maybe hermes performes well due to its longer context window- ruler eval depends on the context length also- the higher the context length=better the eval scores are,update- after testing gemini flash 2.0 maybe this is not right for whatever reason but the scores are self valued here
<br> interesting points that can be brought out with this research- 
<br>1) there exists no fucking bias whatsoever as confirmed by training qwen onto its own base model also
<br> 2) the ruler score values decrease on going left to right in a row due to context length eval getting increased and the model context length is smaller-> leading to lesser context being passed through the model
<br>3) continuation of 1) maybe Models with more stable training curves (Hermes, Gemma) likely have better actual long-context understanding, while volatile models may have learned to "game" certain tasks but lack robust long-context reasoning abilities.while volatile models may have learned to "game" certain tasks but lack robust long-context reasoning abilities.


STUFF TO ADD - GROKKING 

model mean_score std_dev num_spikes spike_density 0 DeepSeek-V3 0.589712 0.242479 20400 0.198937 1 Gemini Lite 0.522428 0.255729 21395 0.196908 2 Gemma 0.549056 0.242001 22428 0.190515 3 Hermes 0.624313 0.237666 21984 0.208018 4 Kimi 0.519051 0.259289 19695 0.195951

alright so after a lot of thinking we have come to a good conclusion that this whole thing is messed up, the art training does not increase the scores by a lot and 