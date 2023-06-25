<span id="setup"></span><h1>Environment Setup<a class="headerlink" href="#environment-setup" title="Permalink to this heading">#</a></h1>
<p>GraphStorm can be installed as a pip package. However, configuring a GraphStorm environment in various Operation Systems is non-trivial, therefore, GraphStorm provides Docker-based running environment for easy deployment.</p>
<section id="setup-graphstorm-docker-environment">
<h2>1. Setup GraphStorm Docker Environment<a class="headerlink" href="#setup-graphstorm-docker-environment" title="Permalink to this heading">#</a></h2>

<h3>Prerequisites<a class="headerlink" href="#prerequisites" title="Permalink to this heading">#</a></h3>
<ol class="arabic simple">
<li><p><strong>Docker</strong>: You need to install Docker in your environment as the <a class="reference external" href="https://docs.docker.com/get-docker/">Docker documentation</a> suggests, and the <a class="reference external" href="https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/install-guide.html">Nvidia Container Toolkit</a>.</p></li>
</ol>
<p>For example, in an AWS EC2 instance without Docker preinstalled, you can run the following commands to install Docker.</p>
<div class="highlight-bash notranslate"><div class="highlight"><pre><span></span>sudo<span class="w"> </span>apt-get<span class="w"> </span>update
sudo<span class="w"> </span>apt<span class="w"> </span>update
sudo<span class="w"> </span>apt<span class="w"> </span>install<span class="w"> </span>Docker.io
</pre></div>
</div>
<p>If using AWS <cite>Deep Learning AMI GPU version</cite>, the Nvidia Container Toolkit has been preinstalled.</p>
<ol class="arabic simple" start="2">
<li><p><strong>GPU</strong>: The current version of GraphStorm requires <strong>at least one Nvidia GPU</strong> installed in the instance.</p></li>
</ol>

</section>
<section id="build-a-graphstorm-docker-image-from-source-code">
<span id="build-docker"></span><h2>Build a GraphStorm Docker image from source code<a class="headerlink" href="#build-a-graphstorm-docker-image-from-source-code" title="Permalink to this heading">#</a></h2>
<p>Please use the following command to build a Docker image from source:</p>
<div class="highlight-bash notranslate"><div class="highlight"><pre><span></span>git<span class="w"> </span>clone<span class="w"> </span>https://github.com/awslabs/graphstorm.git
<span class="nb">cd</span><span class="w"> </span>/path-to-graphstorm/docker/
bash<span class="w"> </span>/path-to-graphstorm/docker/build_docker_oss4local.sh<span class="w"> </span>/path-to-graphstorm/<span class="w"> </span>docker-name<span class="w"> </span>docker-tag
</pre></div>
</div>
<p>There are three arguments of the <code class="docutils literal notranslate"><span class="pre">build_docker_oss4local.sh</span></code>:</p>
<ol class="arabic simple">
<li><p><strong>path-to-graphstorm</strong> (<strong>required</strong>), is the absolute path of the “graphstorm” folder, where you clone and download the GraphStorm source code. For example, the path could be <code class="docutils literal notranslate"><span class="pre">/code/graphstorm</span></code>.</p></li>
<li><p><strong>docker-name</strong> (optional), is the assigned name of the to be built Docker image. Default is <code class="docutils literal notranslate"><span class="pre">graphstorm</span></code>.</p></li>
<li><p><strong>docker-tag</strong> (optional), is the assigned tag name of the to be built docker image. Default is <code class="docutils literal notranslate"><span class="pre">local</span></code>.</p></li>
</ol>
<p>You can use the below command to check if the new Docker image is created successfully.</p>
<div class="highlight-bash notranslate"><div class="highlight"><pre><span></span>docker<span class="w"> </span>image<span class="w"> </span>ls
</pre></div>
</div>
<p>If the build succeeds, there should be a new Docker image, named <em>&lt;docker-name&gt;:&lt;docker-tag&gt;</em>, e.g., <code class="docutils literal notranslate"><span class="pre">graphstorm:local</span></code>.</p>
</section>
<section id="create-a-graphstorm-container">
<h2>Create a GraphStorm Container<a class="headerlink" href="#create-a-graphstorm-container" title="Permalink to this heading">#</a></h2>
<p>First, you need to create a GraphStorm container based on the Docker image built in the previous step.</p>
<p>Run the following command:</p>
<div class="highlight-bash notranslate"><div class="highlight"><pre><span></span>nvidia-docker<span class="w"> </span>run<span class="w"> </span>--network<span class="o">=</span>host<span class="w"> </span>-v<span class="w"> </span>/dev/shm:/dev/shm/<span class="w"> </span>-d<span class="w"> </span>--name<span class="w"> </span><span class="nb">test</span><span class="w"> </span>graphstorm:local
</pre></div>
</div>
<p>This command will create a GraphStorm contained, named <code class="docutils literal notranslate"><span class="pre">test</span></code> and run the container as a daemon.</p>
<p>Then connect to the container by running the following command:</p>
<div class="highlight-bash notranslate"><div class="highlight"><pre><span></span>docker<span class="w"> </span>container<span class="w"> </span><span class="nb">exec</span><span class="w"> </span>-it<span class="w"> </span><span class="nb">test</span><span class="w"> </span>/bin/bash
</pre></div>
</div>
<p>If succeeds, the command prompt will change to the container’s, like</p>
<div class="highlight-console notranslate"><div class="highlight"><pre><span></span><span class="gp">root@ip-address:/#</span>
</pre></div>
</div>
</section>
<section id="setup-graphstorm-with-pip-package">
<span id="setup-pip"></span><h2>2. Setup GraphStorm with pip Packages<a class="headerlink" href="#setup-graphstorm-with-pip-packages" title="Permalink to this heading">#</a></h2>
<section id="id1">
<h3>Prerequisites<a class="headerlink" href="#id1" title="Permalink to this heading">#</a></h3>
<ol class="arabic simple">
<li><p><strong>Linux OS</strong>: The current version of GraphStorm supports Linux as the Operation System. We tested GraphStorm on both Ubuntu (22.04 or later version) and Amazon Linux 2.</p></li>
<li><p><strong>GPU</strong>: The current version of GraphStorm requires <strong>at least one Nvidia GPU</strong> installed in the instance.</p></li>
<li><p><strong>Python3</strong>: The current version of GraphStorm requires Python installed with the version larger than <strong>3.7</strong>.</p></li>
</ol>
</section>
<section id="install-graphstorm">
<h3>Install GraphStorm<a class="headerlink" href="#install-graphstorm" title="Permalink to this heading">#</a></h3>
<p>Users can use <code class="docutils literal notranslate"><span class="pre">pip</span></code> or <code class="docutils literal notranslate"><span class="pre">pip3</span></code> to install GraphStorm.</p>
<div class="highlight-bash notranslate"><div class="highlight"><pre><span></span>pip<span class="w"> </span>install<span class="w"> </span>graphstorm
</pre></div>
</div>
</section>
<section id="install-dependencies">
<h3>Install Dependencies<a class="headerlink" href="#install-dependencies" title="Permalink to this heading">#</a></h3>
<p>GraphStorm requires a set of dependencies, which can be installed with the following <code class="docutils literal notranslate"><span class="pre">pip</span></code> or <code class="docutils literal notranslate"><span class="pre">pip3</span></code> commands.</p>
<div class="highlight-bash notranslate"><div class="highlight"><pre><span></span>pip<span class="w"> </span>install<span class="w"> </span><span class="nv">boto3</span><span class="o">==</span><span class="m">1</span>.26.126
pip<span class="w"> </span>install<span class="w"> </span><span class="nv">botocore</span><span class="o">==</span><span class="m">1</span>.29.126
pip<span class="w"> </span>install<span class="w"> </span><span class="nv">h5py</span><span class="o">==</span><span class="m">3</span>.8.0
pip<span class="w"> </span>install<span class="w"> </span>scipy
pip<span class="w"> </span>install<span class="w"> </span><span class="nv">tqdm</span><span class="o">==</span><span class="m">4</span>.65.0
pip<span class="w"> </span>install<span class="w"> </span><span class="nv">pyarrow</span><span class="o">==</span><span class="m">12</span>.0.0
pip<span class="w"> </span>install<span class="w"> </span><span class="nv">transformers</span><span class="o">==</span><span class="m">4</span>.28.1
pip<span class="w"> </span>install<span class="w"> </span>pandas
pip<span class="w"> </span>install<span class="w"> </span>scikit-learn
pip<span class="w"> </span>install<span class="w"> </span><span class="nv">ogb</span><span class="o">==</span><span class="m">1</span>.3.6
pip<span class="w"> </span>install<span class="w"> </span><span class="nv">psutil</span><span class="o">==</span><span class="m">5</span>.9.5
pip<span class="w"> </span>install<span class="w"> </span><span class="nv">torch</span><span class="o">==</span><span class="m">1</span>.13.1+cu116<span class="w"> </span>--extra-index-url<span class="w"> </span>https://download.pytorch.org/whl/cu116
pip<span class="w"> </span>install<span class="w"> </span><span class="nv">dgl</span><span class="o">==</span><span class="m">1</span>.0.3+cu117<span class="w"> </span>-f<span class="w"> </span>https://data.dgl.ai/wheels/cu117/repo.html
</pre></div>
</div>
</section>
<section id="configure-ssh-no-password-login">
<h3>Configure SSH No-password login<a class="headerlink" href="#configure-ssh-no-password-login" title="Permalink to this heading">#</a></h3>
<p>Use the following commands to configure a local SSH no-password login that GraphStorm relies on.</p>
<div class="highlight-bash notranslate"><div class="highlight"><pre><span></span>ssh-keygen<span class="w"> </span>-t<span class="w"> </span>rsa<span class="w"> </span>-f<span class="w"> </span>~/.ssh/id_rsa<span class="w"> </span>-N<span class="w"> </span><span class="s1">&#39;&#39;</span>
cat<span class="w"> </span>~/.ssh/id_rsa.pub<span class="w"> </span>&gt;&gt;<span class="w"> </span>~/.ssh/authorized_keys
</pre></div>
</div>
<p>Then use this command to test if the SSH no-password login works.</p>
<div class="highlight-bash notranslate"><div class="highlight"><pre><span></span>ssh<span class="w"> </span><span class="m">127</span>.0.0.1
</pre></div>
</div>
<p>If everything is right, the above command will enter another Linux shell process. Then exit this new shell with the command <code class="docutils literal notranslate"><span class="pre">exit</span></code>.</p>
</section>
<section id="clone-graphstorm-toolkits-optional">
<h3>Clone GraphStorm Toolkits (Optional)<a class="headerlink" href="#clone-graphstorm-toolkits-optional" title="Permalink to this heading">#</a></h3>
<p>GraphStorm provides a set of toolkits, including scripts, tools, and examples, which can facilitate the use of GraphStrom.</p>
<ul class="simple">
<li><p><strong>graphstorm/training_scripts/</strong> and <strong>graphstorm/inference_scripts/</strong> include examplar configuration yaml files that used in GraphStorm documentations and tutorials.</p></li>
<li><p><strong>graphstorm/examples</strong> includes Python code for customized models and customized data preparation.</p></li>
<li><p><strong>graphstorm/tools</strong> includes graph partition and related Python code.</p></li>
<li><p><strong>graphstorm/sagemaker</strong> include commands and code to run GraphStorm on Amazon SageMaker.</p></li>
</ul>
<p>Users can clone GraphStorm source code to obtain these toolkits.</p>
<div class="highlight-bash notranslate"><div class="highlight"><pre><span></span>git<span class="w"> </span>clone<span class="w"> </span>https://github.com/awslabs/graphstorm.git
</pre></div>
</div>
<div class="admonition warning">
<p class="admonition-title">Warning</p>
<p>If use this method to setup GraphStorm environment, please replace the argument <code class="docutils literal notranslate"><span class="pre">--ssh-port</span></code> of in launch commands in GraphStorm’s tutorials from 2222 with <strong>22</strong>.</p>
</div>
</section>
</section>
</section>
