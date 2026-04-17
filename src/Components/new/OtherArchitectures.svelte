<script>
  import { tooltip } from "../../tooltip";
</script>

<section>
  <h3 class="body-header">Going Forward: Other Neural Network Architectures</h3>
  <hr />
  <p class="body-text">
    So far, we’ve been looking at a <span class="bold">simple type of neural network</span>
    where information <span class="bold">flows straight from input to output</span> layer by layer.
    In the same way, during learning, the <span class="bold">error flows straight back</span>
    through the network to adjust the weights.
    <br /><br />
    In short, everything moves in a <span class="bold">straight, step-by-step path</span> —
    forward for predictions, and backward for learning. These are often referred to as
    <span class="bold">feed forward neural networks</span>, or
    <span class="bold">artificial neural networks</span>. You may even see them referred to as Multilayer Perceptrons, a callback
    to the early Neural Network compositions of Perceptrons
    <sup
      ><span
        class="info-tooltip"
        title="Indeed, this notion of a network of step-functions 'firing' or not is deeply inspired by the workings of biological neurons in the human brain, thus giving rise to the brain-like analogy often used to describe neural networks."
        use:tooltip
        >[&#8505;]
      </span></sup
    >.
  </p>
  <br />
  <p class="body-text">
    What we’ve seen so far is <span class="bold">just the beginning</span> when it comes to neural networks.
  <br /><br />
  While <span class="bold">feed-forward networks</span> are powerful and widely used, there are
  <span class="bold">many other types of neural network architectures</span> designed for different kinds of problems.
  <br /><br />
  Let’s look at some of the <span class="bold">most popular architectures</span> and what they’re used for.
    </p>
  <br />
  <div>
    <p class="body-text">
      <span class="bold" style="display:block; text-align:center;">Recurrent Neural Networks (RNNs):</span>
      
    <br />
    <span class="bold">Recurrent Neural Networks (RNNs)</span> are different from regular neural networks because they have a kind of <span class="bold">memory</span>.
    This means they can <span class="bold">understand sequences of data</span>,
    where past information matters — like sentences, speech, or time-based data.
    They work by <span class="bold">passing information from one step to the next</span>, so what the model learned earlier can influence what it predicts later.
    That’s why RNNs are useful for tasks like <span class="bold">language processing</span> and <span class="bold">time series prediction</span>, where <span class="bold">context from the past is important</span>.
    </p>
  </div>
  <br />
  <!-- <hr class="splitter" /> -->
  <div>
    <p class="body-text">
      <span class="bold" style="display:block; text-align:center;">Convolutional Neural Networks (CNNs):</span>
       <br />
      <span class="bold">Convolutional Neural Networks (CNNs)</span> are designed to work with <span class="bold">image and spatial data</span>.
      Instead of looking at the whole input at once, they <span class="bold">scan small parts of it step-by-step</span> —
      like a <span class="bold">moving window sliding over an image</span> to find patterns.
      This helps them <span class="bold">detect features</span> like edges, shapes, and objects more efficiently.
      That’s why CNNs are widely used for <span class="bold">image recognition</span>,
      <span class="bold">object detection</span>, and other <span class="bold">computer vision tasks</span>.
      They can also be applied to <span class="bold">sequential data</span> (like time series),
      especially when patterns exist in <span class="bold">local regions</span> of the data.
    </p>
  </div>
  <br />
  <!-- <hr class="splitter" /> -->
  <div>
    <p class="body-text">
      <span class="bold" style="display:block; text-align:center;">Generative Adversarial Networks (GANs):</span>
       <br />
      <span class="bold">Generative Adversarial Networks (GANs)</span> are made up of <span class="bold">two neural networks working against each other</span>.
      One is the <span class="bold">generator</span>, which tries to <span class="bold">create fake data</span> (like images),
      and the other is the <span class="bold">discriminator</span>, which tries to <span class="bold">tell if the data is real or fake</span>.
      They keep competing — the generator gets better at <span class="bold">fooling</span>,
      and the discriminator gets better at <span class="bold">detecting</span>.
      Over time, this process helps the generator learn to <span class="bold">create very realistic data</span>
      by understanding the patterns in the original data.
      That’s why GANs are used for tasks like <span class="bold">image generation</span>,
      <span class="bold">style transfer</span>, and <span class="bold">data augmentation</span>.
    </p>
  </div>
  <br />
  <div>
    <p class="body-text">
      <span class="bold" style="display:block; text-align:center;">Graph Neural Networks:</span>
      <br />
      <span class="bold">Graph Neural Networks (GNNs)</span> are designed to work with <span class="bold">graph-like data</span> —
      where things are connected, like <span class="bold">networks of people, products, or molecules</span>.
      Instead of just looking at individual data points, GNNs focus on <span class="bold">relationships and connections</span>
      between them.
      They learn by <span class="bold">passing information between connected nodes</span>, helping the model understand
      how things influence each other.
      This makes them useful for tasks like <span class="bold">social network analysis</span>,
      <span class="bold">recommendation systems</span>, and <span class="bold">predicting properties of molecules</span>.
    </p>
  </div>
  <br />
  <div>
    <p class="body-text">
      <span class="bold" style="display:block; text-align:center;">Transformer Architectures:</span>
       <br />
      <span class="bold">Transformer models</span> are different from traditional neural networks because they use something called <span class="bold">self-attention</span>.
      This means they can <span class="bold">focus on different parts of the input at the same time</span> and understand how everything is related — even if the information is far apart.
      Because of this, transformers are very good at <span class="bold">handling long sequences</span> and capturing <span class="bold">context</span>.
      They are widely used in tasks like <span class="bold">language translation</span> and <span class="bold">text summarization</span>, where understanding the full context is important.
      Interestingly, they still include <span class="bold">feed-forward networks</span> as part of their design.
      Most modern AI models you hear about today — like the <span class="bold">GPT family</span> — are based on <span class="bold">transformer architectures</span>.
    </p>
  </div>
  <br />
  <br />
  
  <p class="body-text">
    This isn’t a complete list of neural network architectures. Instead, it 
    highlights some key high-level approaches—each with many variations—and 
    new ones continue to emerge every day. Still, it’s a solid starting point 
    to guide you as you explore neural networks and deep learning further.
  </p>
</section>

<style>
  section {
    padding-top: 5rem;
    max-width: var(--max-width);
    margin: auto;
  }
</style>
