<span id="setup"></span><h1>Environment Setup<a class="headerlink" href="#environment-setup" title="Permalink to this heading">#</a></h1>
<p>GraphStorm can be installed as a pip package. However, configuring a GraphStorm environment in various Operation Systems is non-trivial, therefore, GraphStorm provides Docker-based running environment for easy deployment.</p>
<section id="setup-graphstorm-docker-environment">
<h2>1. Setup GraphStorm Docker Environment<a class="headerlink" href="#setup-graphstorm-docker-environment" title="Permalink to this heading">#</a></h2>

<section id="prerequisites">
<h2>Prerequisites<a class="headerlink" href="#prerequisites" title="Permalink to this heading">#</a></h2>
<ol class="arabic simple">
<li><p><strong>Docker</strong>: You need to install Docker in your environment as the <a class="reference external" href="https://docs.Docker.com/get-docker/">Docker documentation</a> suggests, and the <a class="reference external" href="https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/install-guide.html">Nvidia Container Toolkit</a>.</p></li>
</ol>
<p>For example, in an AWS EC2 instance without Docker preinstalled, you can run the following commands to install Docker.</p>
<div class="highlight-bash notranslate"><div class="highlight"><pre><span></span>sudo<span class="w"> </span>apt-get<span class="w"> </span>update
sudo<span class="w"> </span>apt<span class="w"> </span>update
sudo<span class="w"> </span>apt<span class="w"> </span>install<span class="w"> </span>Docker.io
</pre></div>
</div>
<p>If using AWS <cite>Deep Learning AMI GPU version</cite>, the Nvidia Container Toolkit has been preinstalled.</p>
<ol class="arabic simple" start="2">
<li><p><strong>GPU</strong>: The current version of GraphStorm requires <strong>at least one GPU</strong> installed in the instance.</p></li>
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
<h2>2. Setup GraphStorm with pip Package<a class="headerlink" href="#setup-graphstorm-with-pip-package" title="Permalink to this heading">#</a></h2>
</section>