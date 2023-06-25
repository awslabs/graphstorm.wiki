<span id="configurations-partition"></span><h1>Graph Partition<a class="headerlink" href="#graph-partition" title="Permalink to this heading">#</a></h1>
<p>For users who are already familiar with DGL and know how to construct DGL graph, GraphStorm provides two graph partition tools to partition DGL graphs into the required input format for GraphStorm launch tool for training and inference.</p>
<ul class="simple">
<li><p><a class="reference external" href="https://github.com/awslabs/graphstorm/blob/main/tools/partition_graph.py">partition_graph.py</a>: for Node/Edge Classification/Regress task graph partition.</p></li>
<li><p><a class="reference external" href="https://github.com/awslabs/graphstorm/blob/main/tools/partition_graph_lp.py">partition_graph_lp.py</a>: for Link Prediction task graph partition.</p></li>
</ul>
<section id="partition-graph-py-arguments">
<h2><a class="reference external" href="https://github.com/awslabs/graphstorm/blob/main/tools/partition_graph.py">partition_graph.py</a> arguments<a class="headerlink" href="#partition-graph-py-arguments" title="Permalink to this heading">#</a></h2>
<ul class="simple">
<li><p><strong>--dataset</strong>: (<strong>Required</strong>) the graph dataset name defined for the saved DGL graph file.</p></li>
<li><p><strong>--filepath</strong>: (<strong>Required</strong>) the file path of the saved DGL graph file.</p></li>
<li><p><strong>--target-ntype</strong>: the node type for making prediction, required for node classification/regression tasks. This argument is associated with the node type having labels. Current GraphStorm supports <strong>one</strong> predict node type only.</p></li>
<li><p><strong>--ntype-task</strong>: the node type task to perform. Only support <code class="docutils literal notranslate"><span class="pre">classification</span></code> and <code class="docutils literal notranslate"><span class="pre">regression</span></code> so far. Default is <code class="docutils literal notranslate"><span class="pre">classification</span></code>.</p></li>
<li><p><strong>--nlabel-field</strong>: the field that stores labels on the predict node type, <strong>required</strong> if set the <strong>target-ntype</strong>. The format is <code class="docutils literal notranslate"><span class="pre">nodetype:labelname</span></code>, e.g., <cite>“paper:label”</cite>.</p></li>
<li><p><strong>--target-etype</strong>: the canonical edge type for making prediction, <strong>required</strong> for edge classification/regression tasks. This argument is associated with the edge type having labels. Current GraphStorm supports <strong>one</strong> predict edge type only. The format is <code class="docutils literal notranslate"><span class="pre">src_ntype,etype,dst_ntype</span></code>, e.g., <cite>“author,write,paper”</cite>.</p></li>
<li><p><strong>--etype-task</strong>: the edge type task to perform. Only allow <code class="docutils literal notranslate"><span class="pre">classification</span></code> and <code class="docutils literal notranslate"><span class="pre">regression</span></code> so far. Default is <code class="docutils literal notranslate"><span class="pre">classification</span></code>.</p></li>
<li><p><strong>--elabel-field</strong>: the field that stores labels on the predict edge type, required if set the <strong>target-etype</strong>. The format is <code class="docutils literal notranslate"><span class="pre">src_ntype,etype,dst_ntype:labelname</span></code>, e.g., <cite>“author,write,paper:label”</cite>.</p></li>
<li><p><strong>--generate-new-node-split</strong>: a boolean value, required if need the partition script to split nodes for training/validation/test sets. If set this argument <code class="docutils literal notranslate"><span class="pre">true</span></code>, <strong>must</strong> set the <strong>target-ntype</strong> argument too.</p></li>
<li><p><strong>--generate-new-edge-split</strong>: a boolean value, required if need the partition script to split edges for training/validation/test sets. If set this argument <code class="docutils literal notranslate"><span class="pre">true</span></code>, you must set the <strong>target-etype</strong> argument too.</p></li>
<li><p><strong>--train-pct</strong>: a float value (&gt;0. and &lt;1.) with default value <code class="docutils literal notranslate"><span class="pre">0.8</span></code>. If you want the partition script to split nodes/edges for training/validation/test sets, you can set this value to control the percentage of nodes/edges for training.</p></li>
<li><p><strong>--val-pct</strong>: a float value (&gt;0. and &lt;1.) with default value <code class="docutils literal notranslate"><span class="pre">0.1</span></code>. You can set this value to control the percentage of nodes/edges for validation.</p></li>
</ul>
<div class="admonition note">
<p class="admonition-title">Note</p>
<p>The sum of the <strong>train-pct</strong> and <strong>val-pct</strong> should be less than 1. And the percentage of test nodes/edges is the result of 1-(train_pct + val_pct).</p>
</div>
<ul class="simple">
<li><p><strong>--add-reverse-edges</strong>: if add this argument, will add reverse edges to the given graph.</p></li>
<li><p><strong>--retain-original-features</strong>: boolean value to control if use the original features generated by dataset, e.g., embeddings of paper abstracts. If set to <code class="docutils literal notranslate"><span class="pre">true</span></code>, will keep the original features; otherwise we will use the tokenized text for using BERT models to generate embeddings.</p></li>
<li><p><strong>--num-parts</strong>: (<strong>Required</strong>) integer value that specifies partitions the DGL graph to be split. Remember this number because we will need to set it in the model training step.</p></li>
<li><p><strong>--output</strong>: (<strong>Required</strong>) the folder path that the partitioned DGL graph will be saved.</p></li>
</ul>
</section>
<section id="partition-graph-lp-py-arguments">
<h2><a class="reference external" href="https://github.com/awslabs/graphstorm/blob/main/tools/partition_graph_lp.py">partition_graph_lp.py</a> arguments<a class="headerlink" href="#partition-graph-lp-py-arguments" title="Permalink to this heading">#</a></h2>
<ul class="simple">
<li><p><strong>--dataset</strong>: (<strong>Required</strong>) the graph name defined for the saved DGL graph file.</p></li>
<li><p><strong>--filepath</strong>: (<strong>Required</strong>) the file path of the saved DGL graph file.</p></li>
<li><p><strong>--target-etypes</strong>: (<strong>Required</strong>) the canonical edge type for making prediction.  GraphStorm supports <strong>one</strong> predict edge type only. The format is <code class="docutils literal notranslate"><span class="pre">src_ntype,etype,dst_ntype</span></code>, e.g., <cite>“author,write,paper”</cite>.</p></li>
<li><p><strong>--train-pct</strong>: a float value (&gt;0. and &lt;1.) with default value <code class="docutils literal notranslate"><span class="pre">0.8</span></code>. If you want the partition script to split nodes/edges for training/validation/test sets, you can set this value to control the percentage of nodes/edges for training.</p></li>
<li><p><strong>--val-pct</strong>: a float value (&gt;0. and &lt;1.) with default value <code class="docutils literal notranslate"><span class="pre">0.1</span></code>. You can set this value to control the percentage of nodes/edges for validation.</p></li>
</ul>
<div class="admonition note">
<p class="admonition-title">Note</p>
<p>The sum of the <strong>train-pct</strong> and <strong>val-pct</strong> should less than 1. And the percentage of test nodes/edges is the result of 1-(train_pct + val_pct).</p>
</div>
<ul class="simple">
<li><p><strong>--add-reverse-edges</strong>: if add this argument, will add reverse edges to the given graphs.</p></li>
<li><p><strong>--train-graph-only</strong>: boolean value to control if partition the training graph or not, default is <code class="docutils literal notranslate"><span class="pre">true</span></code>.</p></li>
<li><p><strong>--retain-original-features</strong>: boolean value to control if use the original features generated by dataset, e.g., embeddings of paper abstracts. If set to <code class="docutils literal notranslate"><span class="pre">true</span></code>, will keep the original features; otherwise we will use the tokenized text for using BERT models to generate embeddings.</p></li>
<li><p><strong>--retain-etypes</strong>: the list of canonical edge type that will be retained before partitioning the graph. This might be helpful to remove noise edges in this application. Format example: <code class="docutils literal notranslate"><span class="pre">—-retain-etypes</span> <span class="pre">query,clicks,asin</span> <span class="pre">query,adds,asin</span> <span class="pre">query,purchases,asin</span> <span class="pre">asin,rev-clicks,query</span></code>.</p></li>
<li><p><strong>--num-parts</strong>: (<strong>Required</strong>) integer value that specifies partitions the DGL graph to be split. Remember this number because we will need to set it in the model training step.</p></li>
<li><p><strong>--output</strong>: (<strong>Required</strong>) the folder path that the partitioned DGL graph will be saved.</p></li>
</ul>
</section>
</section>