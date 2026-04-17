<script>
  import ForwardNetwork from "./ForwardNetwork.svelte";
  import { onMount } from "svelte";
  import {
    drawActivation,
    network,
    showLayerLine,
    labels,
    showSubScript,
    stepIndex,
    hideWeights,
  } from "../../store";
  import katexify from "../../katexify";
  import { tooltip } from "../../tooltip";

  $stepIndex = 0;
  $network = [2, 1, 1];

  // $: console.log("stepIndex", $stepIndex);

  const target2event = {
    0: () => {
      $showLayerLine = false;
      $network = [2, 1, 1];
      $labels = ["input", "function", "output"];
      $stepIndex = 0;
      $showSubScript = false;
      $drawActivation = false;
      $hideWeights = 2;
    },
    1: () => {
      $showLayerLine = false;
      $network = [2, 1, 1];
      $labels = ["X", "linear", "y"];
      $showSubScript = true;
      $drawActivation = false;
      $stepIndex = 1;
      $hideWeights = 2;
    },
    2: () => {
      $stepIndex = 2;
      $showLayerLine = false;
      $labels = ["X", "linear", "y"];
      $network = [2, 1, 1];
      $drawActivation = false;
      $hideWeights = 2;
    },
    3: () => {
      $stepIndex = 3;
      $labels = ["X", "sigmoid", "y"];
      $showLayerLine = false;
      $network = [2, 1, 1];
      $drawActivation = false;
      $hideWeights = 2;
    },
    4: () => {
      $stepIndex = 4;
      $showLayerLine = false;
      $drawActivation = false;
      $labels = ["X", "step", "y"];
      $network = [2, 1, 1];
      $hideWeights = 2;
    },
    5: () => {
      $stepIndex = 5;
      $showLayerLine = false;
      $drawActivation = true;
      $labels = ["X", "step", "y"];
      $network = [2, 1, 1];
      $hideWeights = 2;
    },
    6: () => {
      $stepIndex = 6;
      $showLayerLine = false;
      $labels = ["X", "step", "step", "y"];
      $network = [2, 1, 1, 1];
      $drawActivation = false;
      $hideWeights = 3;
    },
    7: () => {
      $stepIndex = 7;
      $showLayerLine = true;
      $labels = ["X", "step", "step", "y"];
      $network = [2, 1, 1, 1];
      $drawActivation = false;
      $hideWeights = 3;
    },
    8: () => {
      $stepIndex = 8;
      $showLayerLine = true;
      $labels = ["X", "reLu", "sigmoid", "y"];
      $network = [2, 3, 2, 1];
      $drawActivation = false;
      $hideWeights = 12;
    },
  };

  function fireEvent(entryIndex) {
    if (entryIndex in target2event) {
      target2event[entryIndex]();
    }
  }

  onMount(() => {
    // store elements to track
    const sections = [...document.querySelectorAll(".step")];
    // observe elements to track
    sections.forEach((section) => {
      observer.observe(section);
    });
  });

  // options for intersection observer
  const options = {
    threshold: 0.7,
  };

  let observer = new IntersectionObserver((entries) => {
    entries.forEach((entry) => {
      // check if visible or not
      if (entry.isIntersecting) {
        // resolve stage in graph
        const entryIndex = entry.target.getAttribute("data-index");
        if (entryIndex in target2event) {
          fireEvent(entryIndex);
        }
      }
    });
  }, options);

  const sigmoid =
    "\\begin{aligned} \\text{sigmoid} = \\frac{1}{1+e^{-w_iX_i}} \\end{aligned}";
  const linearEq = `\\begin{aligned} \\text{linear} = \\sum^{n}_{i=1}w_iX_i \\end{aligned}`;
  const stepEq = `\\begin{aligned} \\text{step} = \\begin{cases}
         +1, \\text{if } w_iX_i \\geq 0  \\\\
         -1, \\text{if } w_iX_i < 0
        \\end{cases} \\end{aligned}`;
  const eq = `y=w_0+ w_1X_1  + w_2X_2`;
  const eq1 = `y=w_0+ w_1X_1 `;
</script>

<!-- <h1 class='main-title'>Neural Networks</h1> -->
<section>
  <div class="scrolly-container">
    <div class="charts-container">
      <div class="chart-holder">
        <ForwardNetwork />
      </div>
    </div>
    <div class="steps-container">
      <div class="step" data-index="0">
        <div class="step-content">
          <h2>Building Blocks: Computational Graphs</h2>
          <hr />
          <br />
          <p>
            A computational graph is essentially a way to map out a series of 
            calculations as a visual network of connected steps — like a 
            flowchart for math.
            <br><br>
            Imagine you're baking a cake. You have ingredients (flour, eggs, 
            sugar) and a series of steps (mix, bake, frost). Each step takes 
            some inputs and produces an output. A computational graph does 
            exactly this for mathematical operations.
            <br><br>
            A computational graph has an <b><i>input node where data is fed 
            into the graph</i></b>, a <b><i>function node where the input data 
            is processed</i></b>, and an <b><i>output node where the result of 
            the computation is produced</i></b>.
            <br /><br />
            As we can see, <b><i>data flows in one direction</i></b>, 
            from <b><i>inputs to output</i></b>, through the graph.
          </p>
        </div>
      </div>
      <div class="step" data-index="0">
        <div class="step-content">
          <h2>Why is this useful?</h2>
          <hr />
          <br />
          <p>
          There are three big reasons computational graphs matter:
          <br /><br />
          First, they make complex calculations easy to visualize and debug. 
          Instead of one giant formula, you see each step clearly.
          <br /><br />
          Second, they're the backbone of how computers calculate things 
          efficiently. If two parts of the graph don't depend on each other, 
          a computer can run them at the same time in parallel, saving time.
          <br /><br />
          Third — and this is the big one — they make it trivial to go backwards
          through the calculation. This is called backpropagation, and it's the 
          core trick that allows neural networks (like the ones behind AI) to 
          learn. The graph lets the system figure out "if I tweak input x slightly
          , how does the final output z change?" — for every input, automatically.
          <br /><br />
          Every time you train an ML/DL model, a massive computational graph is being built behind the scenes — 
          sometimes with billions of nodes. Libraries like TensorFlow and 
          PyTorch exist almost entirely to build, optimize, and run these 
          graphs efficiently on GPUs.
          </p>
        </div>
      </div>
      <div class="step" data-index="1">
        <div class="step-content">
          <h2>Linear Regression</h2>
          <hr />
          <br />
          <p>
            We can represent all sorts of algorithms with as computational
            graphs. For example, we can easily represent <b>Linear Regression</b>
            as a computational graph:
            <b><i>{@html katexify(eq1, true)}</i></b>
            To do so, we need only change two things:
            <br /><br />
            1. Add weights to each edge connecting the input nodes to the function
            nodes.<sup
              ><span
                class="info-tooltip"
                title="Note - to map the exact equation above to the chart, one of the X terms should represent the bias term: 1."
                use:tooltip
                >[&#8505;]
              </span></sup
            >
            <br /><br />
            2. Update our function to represent a linear function of a weighted sum:
            <b><i>{@html katexify(linearEq, true)}</i></b>.
            And just like that, we have a computational graph for linear regression!
          </p>
        </div>
      </div>
      <div class="step" data-index="2">
        <div class="step-content">
          <h2>Linear Regression Output</h2>
          <hr />
          <br />
          <p>
            To make things <b><i>really easy to understand</i></b>,
            let’s <b><i>look at what our linear regression model is doing visually</i></b>.
            <br /><br />
            Basically, the model is <b><i>drawing a straight line</i></b> (the
            <b><i>yellow diagonal line</i></b>) that tries to <b><i>fit the input data</i></b> as closely as possible.
            <br /><br />
            As we build <b><i>more complex models</i></b>, this line (or output) will
            <b><i>change and adjust</i></b> based on what the model learns from the data.
          </p>
        </div>
      </div>
      <div class="step" data-index="3">
        <div class="step-content">
          <h2>Logistic Regression</h2>
          <hr />
          <br />
          <p>
            What if the problem changes, and want to switch the model from
            linear regression to <b>Logistic Regression</b>.
            <br /><br />
            We can just add another input,and update the function in our computational
            graph, changing the linear function to a sigmoid function:
            <b><i>{@html katexify(sigmoid, true)}</i></b>
            Now, we can see the model output (the decision region background) reflect
            our new classification problem and dataset.
          </p>
        </div>
      </div>
      <div class="step" data-index="4">
        <div class="step-content">
          <h2>Perceptrons</h2>
          <hr />
          <br />
          <p>
            Computational graph setup makes it trivial to model different
            algorithms. For example, if we want to model a Perceptron instead of
            logistic regression, we need only switch our logistic function to a
            step function:
            <b><i>{@html katexify(stepEq, true)}</i></b>
            Note that the classification region in our model output changed as well,
            to reflect the new model being represented.
          </p>
        </div>
      </div>
      <div class="step" data-index="5">
        <div class="step-content">
          <h2>Activation Functions & Artificial Neurons</h2>
          <hr />
          <br />
          <p>
            In a neural network, this function node we're changing is very
            special - we call it an <span class="bold">Artificial Neuron</span>.
            <br /><br />
            An artificial neuron is a fundamental computational element that receives
            inputs, performs a weighted operation on these inputs, and passes the
            result through a function.
            <br /><br />In neural networks, these functions <i>must</i> be
            non-linear, and are referred to as
            <span class="bold">Activation Functions</span>.
            <br /><br />
            Remember the neuron we talked about earlier? It collects signals, 
            adds them up, and decides whether to <b><i>fire</i></b> or not. The activation function is the decision-maker — it's the rule that decides how strongly the neuron should fire, or whether it should fire at all.
            <br /><br />
            Think of a light dimmer switch in your living room.
            <br /><br />
            <b><i>1. A simple on/off switch = old style (either fires or doesn't)</i></b>.
            <br /><br />
            <b><i>2. A dimmer switch = modern activation function (can fire a little, a lot, or not at all)</i></b>
          </p>
        </div>
      </div>
      <div class="step" data-index="6">
        <div class="step-content">
          <h2>Neural Networks</h2>
          <hr />
          <br />
          <p>
            Nothing is stopping us from chaining multiple artificial neurons
            together, feeding one to another. <span class="bold"
              >This is all a neural network is!</span
            >
            <br /><br />
            In fact, the original neural networks were called
            <span class="bold">multilayer perceptrons</span> because they were composed
            of layers of perceptrons (artificial neurons with step functions) feeding
            one into another!
          </p>
        </div>
      </div>
      <div class="step" data-index="7">
        <div class="step-content">
          <h2>Architecture</h2>
          <hr />
          <br />

          <p>
            In general, a neural network architecture consists of three layer
            types:
            <br /><br /><span class="bold">Input layer:</span> A layer with a
            node for each network input.
            <br /><br /><span class="bold">Hidden Layer(s):</span> A layer full
            of artificial neurons.
            <br /><br /><span class="bold">Output Layer:</span> A layer
            representing the network's output.
            <br /><br />
            There should only be one input and one output layer, but there may be
            an arbitrary number of hidden layers.
          </p>
        </div>
      </div>

      <div class="step" data-index="8">
        <div class="step-content">
          <h2>Designing Neural Networks: Art vs Science</h2>
          <hr />
          <br />
          <p>
          Designing a neural network is <span class="bold">not an exact science</span> — it’s more like <span class="bold">trial and experimentation</span>.
          <br /><br />
          The <span class="bold">input and output layers</span> are usually fixed based on the problem you’re solving, but the <span class="bold">hidden layers</span> are where you have flexibility.
          <br /><br />
          You can make a network <span class="bold">wide</span> (more neurons in a layer) or <span class="bold">deep</span> (more layers stacked together).
          <br /><br />
          Adding more neurons or layers helps the model <span class="bold">learn complex patterns</span>, but it also <span class="bold">increases the risk of overfitting</span> and <span class="bold">requires more computing power</span>.
          </p>
        </div>
      </div>
    </div>
  </div>
</section>

<style>
  section {
    padding-bottom: 5rem;
    max-width: 1200px;
    margin: auto;
  }

  .scrolly-container {
    text-align: center;
    display: flex;
    margin-top: 0;
    padding-top: 0;
    flex-direction: row;
    padding-left: 1rem;
    width: 88%;
    margin: auto;
  }

  .charts-container {
    position: sticky;
    top: 25%;
    width: 100%;
    height: 45vh;
    margin-right: 2%;
    flex: 0 0 60%; /* This item will take up 70% of the container's width */
  }

  .steps-container {
    /* border: 2px solid red; */
    width: 100%;
  }

  .chart-holder {
    width: 100%;
    height: 100%;
  }

  .step {
    position: relative;
    scroll-snap-align: center;
    display: flex;
    flex-direction: column;
    min-height: 100vh;
    height: 90vh;
    display: flex;
    place-items: center;
    justify-content: flex-start;
    padding: 1rem;
    padding-right: 1.4rem;
  }
  .step {
    height: 100vh;
  }

  .step-content {
    text-align: left;
    font-size: var(--size-default);
    font-family: var(--font-light);
    padding-left: 1.5rem;
    background-color: var(--white);
    border: 5px solid var(--squidink);
    padding: 20px;
  }

  .step-content > h2 {
    font-family: var(--font-heavy);
    text-transform: uppercase;
    font-size: var(--size-default);
  }

  .step-content > p {
    font-size: var(--size-default);
    font-family: var(--font-light);
  }

  hr {
    width: 100%;
  }

  /* .step > * {
      opacity: 1;
      transform: translate3d(0, 4rem, 0);
      transition: opacity 800ms var(--delay),
        transform 800ms cubic-bezier(0.13, 0.07, 0.26, 0.99) var(--delay);
    } */

  /* Comment out the following line to always make it 'text-on-top' */
  @media screen and (max-width: 950px) {
    .scrolly-container {
      display: block;
      top: 30%;
      width: 99%;
      padding-left: 0;
    }

    .step {
      height: 120vh;
      padding: 0;
      padding-right: 0;
      margin-bottom: 50vh;
    }

    .step-content {
      text-align: left;
      font-size: var(--size-default);
      font-family: var(--font-light);
      padding-left: 0;
      background-color: rgba(255, 255, 255, 0.93);
      border: 3px solid var(--squidink);
      padding: 10px;
      line-height: 1.1;
    }
    .steps-container {
      pointer-events: none;
    }
    .charts-container {
      top: 25%;
      width: 100%;
      height: 45vh;
      margin-right: 0%;
      flex: 0 0 100%;
    }
  }
  /* 
  @media screen and (max-width: 950px) {
    .scrolly-container {
      display: block;
      flex-direction: column-reverse;
      top: 30%;
      width: 99%;
      padding-left: 0;
    }

    .steps-container {
      pointer-events: none;
    }

    .charts-container {
      top: 20.5%;
      width: 95%;
      margin: auto;
      top: 25%;
      width: 100%;
      height: 45vh;
      margin-right: 0%;
    }

    .step {
      height: 130vh;
    }

    .step-content {
      width: 95%;
      max-width: 768px;
      font-size: 15px;
      line-height: 1.3;
      background: rgba(241, 243, 243, 0.913);
    }
    .charts-container {
      top: 25%;
      width: 100%;
      height: 45vh;
      margin-right: 0%;
      flex: 0 0 100%;
    }
  } */
</style>
