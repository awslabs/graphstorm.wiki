<div class="highlight-python notranslate"><div class="highlight"><pre><span></span><span class="n">python3</span> <span class="o">-</span><span class="n">m</span> <span class="n">graphstorm</span><span class="o">.</span><span class="n">run</span><span class="o">.</span><span class="n">launch</span> \
        <span class="o">--</span><span class="n">workspace</span> <span class="o">/</span><span class="n">graphstorm</span><span class="o">/</span><span class="n">examples</span><span class="o">/</span><span class="n">customized_models</span><span class="o">/</span><span class="n">HGT</span> \
        <span class="o">--</span><span class="n">part</span><span class="o">-</span><span class="n">config</span> <span class="o">/</span><span class="n">data</span><span class="o">/</span><span class="n">acm_nc</span><span class="o">/</span><span class="n">acm</span><span class="o">.</span><span class="n">json</span> \
        <span class="o">--</span><span class="n">ip</span><span class="o">-</span><span class="n">config</span> <span class="o">/</span><span class="n">data</span><span class="o">/</span><span class="n">ip_list</span><span class="o">.</span><span class="n">txt</span> \
        <span class="o">--</span><span class="n">num</span><span class="o">-</span><span class="n">trainers</span> <span class="mi">2</span> \
        <span class="o">--</span><span class="n">num</span><span class="o">-</span><span class="n">servers</span> <span class="mi">1</span> \
        <span class="o">--</span><span class="n">num</span><span class="o">-</span><span class="n">samplers</span> <span class="mi">0</span> \
        <span class="o">--</span><span class="n">ssh</span><span class="o">-</span><span class="n">port</span> <span class="mi">2222</span> \
        <span class="n">hgt_nc</span><span class="o">.</span><span class="n">py</span> <span class="o">--</span><span class="n">yaml</span><span class="o">-</span><span class="n">config</span><span class="o">-</span><span class="n">file</span> <span class="n">acm_nc</span><span class="o">.</span><span class="n">yaml</span> \
                  <span class="o">--</span><span class="n">node</span><span class="o">-</span><span class="n">feat</span> <span class="n">paper</span><span class="p">:</span><span class="n">feat</span><span class="o">-</span><span class="n">author</span><span class="p">:</span><span class="n">feat</span><span class="o">-</span><span class="n">subject</span><span class="p">:</span><span class="n">feat</span> \
                  <span class="o">--</span><span class="n">num</span><span class="o">-</span><span class="n">heads</span> <span class="mi">8</span>
</pre></div>
</div>
<p>The argument value of <code class="docutils literal notranslate"><span class="pre">--part-config</span></code> is the JSON file coming from the <a class="reference internal" href="tutorials-own-data#outputs-of-graph-construction"><span class="std std-ref">outputs</span></a> of the <a class="reference internal" href="#step-1-convert-your-graph-data-into-required-format"><span class="std std-ref">Step 1</span></a>.</p>
<div class="admonition note">
<p class="admonition-title">Note</p>
<p>To try this runnable example, please follow the <a class="reference external" href="https://github.com/awslabs/graphstorm/tree/main/examples/customized_models/HGT">GraphStorm examples readme</a>.</p>
</div>
</section>
