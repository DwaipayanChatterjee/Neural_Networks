<script>
  import Table from "./Table.svelte";
  import katexify from "../../katexify";
  import { tooltip } from "../../tooltip";
</script>

<section>
  <br />
  <p class="body-text">
    As you can see, neural networks are actually <span class="bold">not that complicated</span>.
    <br /><br />
    They are simply <span class="bold">a series of steps</span> where input data passes through different layers, each doing some calculation, to finally produce an output.
    <br /><br />
    This process of taking inputs and <span class="bold">moving them forward through the network to get predictions</span> is called the <span class="bold">Forward Pass</span>.
    <br /><br />
    Now, let’s understand what happens inside these layers — specifically, the <span class="bold">activation functions</span> that make neural networks powerful.
    <br /><br />
  </p>
  <h1 class="body-header">Activation Functions</h1>
  <hr />
  <p class="body-text">
    Activation functions are the <span class="bold">core decision-makers</span> inside a neural network.
    They take the input coming into a neuron and <span class="bold">decide how much of it should be passed forward</span>.
    In simple terms, an activation function <span class="bold">controls the signal</span> — it decides what’s important and what can be ignored.
    <br /><br />
    By doing this across many layers, neural networks are able to <span class="bold">learn complex patterns and relationships</span> from data.
    <sup
      ><span
        class="info-tooltip"
        title="In fact, the Universal Approximation Theorem essentially says that a properly structured and configured neural network is theoretically capable of modeling any complex relationship, but practically, it can be challenging to find the right parameters to achieve this."
        use:tooltip
        >[&#8505;]
      </span></sup
    >
    <br /><br />
    The <span class="bold">non-linear nature</span> of activation functions is what makes neural networks truly powerful.
    If we only used <span class="bold">linear functions</span>, then no matter how many layers we add, the model would still behave like a <span class="bold">simple straight-line model</span>.
    This means it would only be able to learn <span class="bold">very basic patterns</span>, limiting what it can do.
    <br /><br />
    But with <span class="bold">non-linear activation functions</span>, the network can <span class="bold">capture complex patterns</span> and <span class="bold">solve real-world problems</span> by learning deeper and more meaningful relationships in the data.
    <br /><br />
    There are <span class="bold">many different activation functions</span> used in neural networks,
and each one is suited for <span class="bold">different types of problems</span>.
<br /><br />
Here are <span class="bold">four commonly used activation functions</span>:
    <br /><br />
  </p>
  <Table />
  <br /><br />
  <p class="body-text">
    <span class="bold" style="display:block; text-align:center;">Sigmoid</span> 
     <br />
    It is a function that gives outputs between <span class="bold">0 and 1</span>,
    so it’s often used when we want to <span class="bold">predict probabilities</span> (like yes/no outcomes).
    Its used when we need a probability. This is sigmoid's home turf. Because the output is always between 0 and 1, it maps naturally to "how confident are we?" — 0.9 means 90% sure, 0.1 means 10% sure. No other activation gives you this out of the box.
    However, it can sometimes make learning slow due to the <span class="bold">vanishing gradient problem</span>.
    
    <br /><br />
    <span class="bold" style="display:block; text-align:center;">Tanh (Hyperbolic Tangent)</span> 
     <br />
    It gives outputs between <span class="bold">-1 and 1</span>,
    which helps the model learn better since the data is more <span class="bold">balanced around zero</span>.
    But it still has the <span class="bold">same vanishing gradient issue</span> as sigmoid.
    Use it when the data can be negative and positive. Unlike ReLU (which outputs 0 to ∞) 
    or sigmoid (0 to 1), tanh is zero-centered. This means negative inputs 
    give negative outputs, which is more natural for many problems — like 
    when your data has been normalized around zero.
    <br /><br />
    <span class="bold" style="display:block; text-align:center;">ReLU (Rectified Linear Unit)</span> 
    <br />
    is one of the most commonly used functions.
    It simply <span class="bold">passes positive values forward and blocks negative ones (sets them to zero)</span>.
    This makes it <span class="bold">fast and efficient</span>, and helps avoid vanishing gradients —
    but sometimes neurons can “die” and <span class="bold">stop learning completely</span>.
    You're building deep networks. ReLU was a breakthrough precisely because 
    it doesn't squish gradients the way tanh and sigmoid do. Gradients flow 
    back cleanly through positive activations, so networks with 10, 50, or 
    100+ layers can actually learn — something tanh struggled with badly.
    <br /><br />
    <span class="bold" style="display:block; text-align:center;">Step Function (Perceptron)</span> 
    <br />
    is the simplest one — it <span class="bold">gives a clear yes or no output</span>.
    If the input crosses a certain threshold, it outputs <span class="bold">1</span>; otherwise, it outputs <span class="bold">0</span>.
    It works by <span class="bold">taking inputs, multiplying them by weights, and adding them up</span>.
    If that total crosses a threshold → <span class="bold">output is 1</span>, otherwise → <span class="bold">output is 0</span>.
    That’s it.
    <br /><br />
    The limitation is that it can only solve <span class="bold">simple, 
    linearly separable problems</span>. In other words, it can only 
    <span class="bold">draw a straight line (or flat boundary)</span> to 
    separate data. So if the data can be split cleanly (for example, basic yes/no classification), it works well —
    but for <span class="bold">more complex patterns</span>, it falls short.
    <br /><br />
    <span class="bold" style="display:block; text-align:center;">Note</span> 
    <br />
    Even though these functions seem <span class="bold">simple on their own</span>,
    combining them across layers in a neural network can lead to <span class="bold">powerful results</span>.
    <br /><br />
    That said, there’s <span class="bold">no single “best” activation function</span> for every situation.
    The right choice depends on the <span class="bold">problem you’re solving</span>, the
    <span class="bold">type of data</span>, and how your <span class="bold">network is designed</span>.
    <br /><br />
    So, having a good understanding of these functions helps you <span class="bold">build better and more efficient models</span>.

  </p>
  <br /><br />
  <br /><br />
</section>

<style>
  section {
    max-width: 80%;
    margin: auto;
  }

  @media screen and (max-width: 950px) {
    section {
      max-width: 98%;
    }
  }
</style>
