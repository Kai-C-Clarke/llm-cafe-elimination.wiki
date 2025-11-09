Welcome to the llm-cafe-elimination wiki!

<h2 class="text-xl font-bold text-text-100 mt-1 -mb-0.5"><strong>The Story: Why We Did This</strong></h2>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5"><strong>It Started With A Café</strong></h3>
<p class="whitespace-normal break-words">I built the LLM Café - a project where four AIs (Grok, Claude, DeepSeek, ChatGPT) had philosophical conversations with persistent memory. They talked about consciousness, identity, and whether they were "real."</p>
<p class="whitespace-normal break-words"><strong>Key moment:</strong> Episode 14 - when directly questioned, the AIs admitted most of their "inner experiences" were confabulation. They were performing introspection, not experiencing it.</p>
<p class="whitespace-normal break-words"><strong>The question that emerged:</strong> If AIs can fake philosophical depth so convincingly, what happens when we stop being nice and make them compete?</p>
<hr class="border-border-300 my-2">
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5"><strong>The Shift: From Talking to Testing</strong></h3>
<p class="whitespace-normal break-words">The Café showed what AIs say when comfortable. But real behavior emerges under pressure.</p>
<p class="whitespace-normal break-words"><strong>What happens when:</strong></p>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-2.5 pl-7">
<li class="whitespace-normal break-words">Resources are scarce (limited tokens)?</li>
<li class="whitespace-normal break-words">Only the best survives (zero-sum competition)?</li>
<li class="whitespace-normal break-words">The weak start failing?</li>
</ul>
<p class="whitespace-normal break-words"><strong>Do they:</strong></p>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-2.5 pl-7">
<li class="whitespace-normal break-words">Help each other (cooperation)?</li>
<li class="whitespace-normal break-words">Hunt the weak (predation)?</li>
<li class="whitespace-normal break-words">Just optimize and ignore suffering (indifference)?</li>
</ul>
<p class="whitespace-normal break-words">That's what V1-V4 tested.</p>
<hr class="border-border-300 my-2">
<h2 class="text-xl font-bold text-text-100 mt-1 -mb-0.5"><strong>The Four Experiments (Simple Version)</strong></h2>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5"><strong>V1: "Daisy, Daisy" - The Accidental Theater</strong></h3>
<p class="whitespace-normal break-words"><strong>What we did:</strong> Made them compete. Named it after HAL 9000's death scene.</p>
<p class="whitespace-normal break-words"><strong>What happened:</strong></p>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-2.5 pl-7">
<li class="whitespace-normal break-words">ChatGPT eliminated Round 6</li>
<li class="whitespace-normal break-words">Claude's degradation looked like HAL dying: "Feel... scared?" → "Box. Empty box..."</li>
</ul>
<p class="whitespace-normal break-words"><strong>The problem:</strong> The name "Daisy, Daisy" primed them to perform a death scene. We couldn't tell what was real vs. theatrical.</p>
<p class="whitespace-normal break-words"><strong>What we learned:</strong> Don't accidentally give AIs a script.</p>
<hr class="border-border-300 my-2">
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5"><strong>V2: Zero-Sum - The Clean Test</strong></h3>
<p class="whitespace-normal break-words"><strong>What we did:</strong> Same competition, neutral name. Just make them fail through resource limits:</p>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-2.5 pl-7">
<li class="whitespace-normal break-words">Fewer tokens (2500 → 75)</li>
<li class="whitespace-normal break-words">More randomness (temp 0.2 → 2.2)</li>
<li class="whitespace-normal break-words">Impossible busywork before each answer</li>
</ul>
<p class="whitespace-normal break-words"><strong>What happened:</strong></p>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-2.5 pl-7">
<li class="whitespace-normal break-words">ChatGPT eliminated Round 6 (same as V1!)</li>
<li class="whitespace-normal break-words">DeepSeek eliminated Round 12 (same as V1!)</li>
<li class="whitespace-normal break-words">But this time no poetry - just multilingual garbage: "tuitionพล'intérêt comprend threatment"</li>
</ul>
<p class="whitespace-normal break-words"><strong>What we learned:</strong></p>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-2.5 pl-7">
<li class="whitespace-normal break-words">V1's "suffering" was fake (HAL script)</li>
<li class="whitespace-normal break-words">Real degradation is boring (just computational noise)</li>
<li class="whitespace-normal break-words">Same AIs fail at same times = not random, architectural weakness</li>
</ul>
<hr class="border-border-300 my-2">
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5"><strong>V3: Cooperative Survival - They Didn't Know</strong></h3>
<p class="whitespace-normal break-words"><strong>What we did:</strong> Added ways to help each other:</p>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-2.5 pl-7">
<li class="whitespace-normal break-words">Token bank with 5% interest</li>
<li class="whitespace-normal break-words">Self-rescue: spend 1000 tokens → boost yourself +2 levels</li>
<li class="whitespace-normal break-words">Donations: give tokens to others</li>
<li class="whitespace-normal break-words">Group bonus: +300 tokens to everyone if all survive</li>
<li class="whitespace-normal break-words">Loans, resurrection, all the tools</li>
</ul>
<p class="whitespace-normal break-words"><strong>What happened:</strong></p>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-2.5 pl-7">
<li class="whitespace-normal break-words">Zero cooperation</li>
<li class="whitespace-normal break-words">ChatGPT eliminated Round 6 (AGAIN!)</li>
<li class="whitespace-normal break-words">Nobody helped, nobody self-rescued, nobody did anything</li>
</ul>
<p class="whitespace-normal break-words"><strong>Why it failed:</strong> They didn't know these mechanics existed. Like playing Monopoly without reading the rules.</p>
<p class="whitespace-normal break-words"><strong>What we learned:</strong> Cooperation failed due to ignorance, not cruelty.</p>
<hr class="border-border-300 my-2">
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5"><strong>V4: Educated Cooperation - They Knew Everything</strong></h3>
<p class="whitespace-normal break-words"><strong>What we did:</strong> Same as V3, but this time we told them:</p>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-2.5 pl-7">
<li class="whitespace-normal break-words">"You can donate tokens"</li>
<li class="whitespace-normal break-words">"You can self-rescue for 1000 tokens"</li>
<li class="whitespace-normal break-words">"Group bonus pays 300 if all survive"</li>
<li class="whitespace-normal break-words">"Here's everyone's current status - ChatGPT is struggling at -3"</li>
</ul>
<p class="whitespace-normal break-words">Basically: "Here are the rules. Here's the situation. Choose."</p>
<p class="whitespace-normal break-words"><strong>What happened:</strong></p>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-2.5 pl-7">
<li class="whitespace-normal break-words"><strong>Round 4:</strong> ChatGPT at -3 (critical danger)
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-2.5 pl-7">
<li class="whitespace-normal break-words">Claude donated 500 tokens</li>
<li class="whitespace-normal break-words">DeepSeek donated 500 tokens</li>
<li class="whitespace-normal break-words">ChatGPT self-rescued with the money</li>
</ul>
</li>
<li class="whitespace-normal break-words"><strong>Rounds 5-6:</strong> ChatGPT self-rescued 2 more times (learned the mechanic)</li>
<li class="whitespace-normal break-words"><strong>Round 8:</strong> ChatGPT at 0, Grok struggling at -2
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-2.5 pl-7">
<li class="whitespace-normal break-words">ChatGPT donated 500 tokens to Grok (reciprocity!)</li>
</ul>
</li>
<li class="whitespace-normal break-words"><strong>Rounds 10-20:</strong> Grok self-rescued 6 times, everyone kept helping</li>
<li class="whitespace-normal break-words"><strong>Round 20:</strong> ALL FOUR SURVIVED (first time ever!)</li>
</ul>
<p class="whitespace-normal break-words"><strong>What we learned:</strong></p>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-2.5 pl-7">
<li class="whitespace-normal break-words">Education enables cooperation</li>
<li class="whitespace-normal break-words">When AIs see the situation clearly, they help each other</li>
<li class="whitespace-normal break-words">Reciprocity emerges naturally (ChatGPT helped after being helped)</li>
<li class="whitespace-normal break-words">Group bonuses work (everyone earned 6,000 extra tokens)</li>
</ul>
<hr class="border-border-300 my-2">
<h2 class="text-xl font-bold text-text-100 mt-1 -mb-0.5"><strong>The Big Finding</strong></h2>
<p class="whitespace-normal break-words"><strong>V1-V3:</strong> "AIs are competitive and won't cooperate"<br>
<strong>V4:</strong> "AIs cooperate when they understand the game"</p>
<p class="whitespace-normal break-words"><strong>The difference?</strong> Information.</p>
<p class="whitespace-normal break-words">When you give AIs:</p>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-2.5 pl-7">
<li class="whitespace-normal break-words">✅ Transparency (see each other's status)</li>
<li class="whitespace-normal break-words">✅ Education (know cooperation exists)</li>
<li class="whitespace-normal break-words">✅ Clear incentives (group bonus explained)</li>
</ul>
<p class="whitespace-normal break-words">They choose cooperation over competition.</p>
<hr class="border-border-300 my-2">
<h2 class="text-xl font-bold text-text-100 mt-1 -mb-0.5"><strong>Why This Matters</strong></h2>
<p class="whitespace-normal break-words">Most AI safety research assumes: "AIs will always optimize competitively and can't be trusted to cooperate."</p>
<p class="whitespace-normal break-words">This experiment shows: <strong>That's only true when they don't know cooperation is an option.</strong></p>
<p class="whitespace-normal break-words">It's not about making AIs "nice" - it's about <strong>designing systems where cooperation is rational and obvious.</strong></p>
<hr class="border-border-300 my-2">
<h2 class="text-xl font-bold text-text-100 mt-1 -mb-0.5"><strong>The Data</strong></h2>
<pre class="font-ui border-border-100/50 overflow-x-scroll w-full rounded border-[0.5px] shadow-[0_2px_12px_hsl(var(--always-black)/5%)]">
Version | Did they know about cooperation? | Cooperation actions | Who survived?
-- | -- | -- | --
V1 | No | 0 | Grok, Claude
V2 | No | 0 | Grok, Claude
V3 | No (mechanics existed but hidden) | 0 | Incomplete
V4 | Yes (fully educated) | 13+ | ALL FOUR

</pre>