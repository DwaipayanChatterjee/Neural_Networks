<script>
  import NetworkBackProp from "./NetworkBackProp.svelte";
  import { onMount } from "svelte";
  import {
    networkBp,
    stepIndexBp,
    bpStage,
    bpbind,
    drawErrorCircle,
    bpSlope,
    bpIntercept,
    fillRule,
    strokeRule,
    bpWeights,
  } from "../../store";
  import katexify from "../../katexify";

  $networkBp = [2, 2, 1, 1];

  const animationDuration = 500;

  const target2event = {
    0: () => {
      $stepIndexBp = 0;
      $fillRule = 0;
      $strokeRule = 0;
      $bpStage = 0.2;
      $bpSlope = 0;
      $bpIntercept = 0.75;
      animation0();
    },

    1: () => {
      $bpStage = 1;
      $fillRule = 1;
      $strokeRule = 1;
    },
    2: () => {
      $bpSlope = 0;
      $bpIntercept = 0.55;
      $bpStage = 2;
      animation2();
    },
    3: () => {
      $bpSlope = 0;
      $bpIntercept = 0.55;
      $stepIndexBp = 2;
      $bpStage = 1;
      animation3();
    },
    4: () => {
      //   $bpIntercept += 0.1;
      // $bpSlope += -0.35;
      $bpSlope = -0.35;
      $bpIntercept = 0.65;
      $stepIndexBp = 2;
      $bpStage = 1;
      animation4(); // Call the function immediately
      setTimeout(animation4, animationDuration * 2.2);
    },
  };

  function fireEvent(entryIndex) {
    if (entryIndex in target2event) {
      target2event[entryIndex]();
    }
  }

  function animation1() {
    $strokeRule = 0;
    setTimeout(() => {
      $strokeRule = 1;
    }, animationDuration);
  }
  function animation0() {
    $drawErrorCircle = false;
    $fillRule = 0;
    $strokeRule = 0;
    let animationSelections = [];

    const selector = `animateMotion#animatePathForwardBp1`;
    const selection = $bpbind.querySelectorAll(selector);
    animationSelections.push({ selection: selection });
    // trigger animation
    animationSelections.forEach((element) => {
      setTimeout(() => {
        element.selection.forEach((selection) => {
          selection.beginElement();
        });
      }, 100);
    });
    // draw circle at end of animation
    setTimeout(() => {
      $fillRule = 1;
    }, 3 * animationDuration);
  }

  function animation2() {
    let animationSelections = [];

    const selector = `animateMotion#animatePathBackward3`;
    const selection = $bpbind.querySelectorAll(selector);
    animationSelections.push({ selection: selection });
    animationSelections.forEach((element) => {
      setTimeout(() => {
        element.selection.forEach((selection) => {
          selection.beginElement();
        });
      }, 100);
    });

    setTimeout(() => {
      $fillRule = 2;
      $strokeRule = 2;
      updateWeights();
    }, 3 * animationDuration);
  }

  function animation3() {
    if ($bpSlope > -1.046) {
      let animationSelections = [];

      const selector1 = `animateMotion#animatePathForwardBp1`;
      const selection1 = $bpbind.querySelectorAll(selector1);
      animationSelections.push({ selection: selection1 });
      const selector = `animateMotion#animatePathBackward3`;
      const selection = $bpbind.querySelectorAll(selector);
      animationSelections.push({ selection: selection });
      // trigger animation
      animationSelections.forEach((element, i) => {
        setTimeout(() => {
          element.selection.forEach((selection) => {
            selection.beginElement();
          });
        }, i * 3 * animationDuration);
      });
      setTimeout(() => {
        $fillRule = 3;
        $strokeRule = 3;
        //     $bpIntercept += 0.1;
        // $bpSlope += -0.3;
        $bpSlope = -0.3;
        $bpIntercept = 0.56;
        $strokeRule += 1;
        $fillRule += 1;
        updateWeights();
        // updateMetrics();
      }, 6 * animationDuration);
    } else {
      return;
    }
  }
  function animation4() {
    if ($bpSlope > -1.046) {
      let animationSelections = [];

      const selector1 = `animateMotion#animatePathForwardBp1`;
      const selection1 = $bpbind.querySelectorAll(selector1);
      animationSelections.push({ selection: selection1 });
      const selector = `animateMotion#animatePathBackward3`;
      const selection = $bpbind.querySelectorAll(selector);
      animationSelections.push({ selection: selection });
      // trigger animation
      animationSelections.forEach((element, i) => {
        setTimeout(() => {
          element.selection.forEach((selection) => {
            selection.beginElement();
          });
        }, i * 3 * animationDuration);
      });
      setTimeout(() => {
        $fillRule = 3;
        $strokeRule = 3;
        updateMetrics();
      }, 6 * animationDuration);
    } else {
      return;
    }
  }

  function restartAnimation3() {
    $bpSlope = 0;
    $bpIntercept = 0.55;
    $strokeRule += 1;
    $fillRule += 1;
    updateWeights();
    animation3();
  }

  function restartAnimation4() {
    $bpSlope = -0.3;
    $bpIntercept = 0.56;

    $strokeRule += 1;
    $fillRule += 1;
    updateWeights();
    animation4();
    setTimeout(animation4, animationDuration * 2.2);
  }

  function updateWeights() {
    bpWeights.update((values) => {
      return values.map((value) => {
        const randomChange = Math.floor(Math.random() * 8); // generate a random integer between 0 and 5
        const randomDirection = Math.random() < 0.5 ? -1 : 1; // randomly choose whether to add or subtract
        return Math.max(
          1,
          Math.min(14, value + randomChange * randomDirection)
        ); // ensure the value stays within the range of 1 to 10
      });
    });
  }

  function updateMetrics() {
    $bpIntercept += 0.1;
    $bpSlope += -0.3;
    // update these to trigger color updates without forced remount
    $strokeRule += 1;
    $fillRule += 1;
    updateWeights();
  }

  onMount(() => {
    // store elements to track
    const sections = [...document.querySelectorAll(".step-bp")];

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
</script>

<div id="backpropagation-section">
  <h1 class="body-header">How Networks Learn ? : Backpropagation</h1>
  <hr />
  <p class="body-text">
  Now that we understand <span class="bold">activation functions</span> and their role,
  let’s look at <span class="bold">how neural networks actually learn</span>.
  This is where <b><i>Backpropagation</i></b> comes in.
  <br /><br />
  Backpropagation is the process that helps the network <span class="bold">improve its predictions over time</span>.
  In simple terms, it <span class="bold">adjusts the weights</span> so the model gets better and better.
  <br /><br />
  Here’s the idea: the network makes a prediction, checks <span class="bold">how wrong it was</span>,
  and then <span class="bold">goes backward through the layers to fix its mistakes</span>.
  <br /><br />
  By doing this step-by-step, it <span class="bold">reduces the error</span> and learns from the data.
  <br /><br />
  To make this easier to understand, let’s <span class="bold">visualize the process step-by-step</span>.
  <br /><br />
    
  </p>
  <br />
  <br />
  <div id="container">
    <section>
      <div class="scrolly-container-backprop">
        <div class="charts-container-backprop">
          <div class="chart-holder-backprop">
            <NetworkBackProp />
          </div>
        </div>
        <div class="steps-container-backprop">
          <div class="step-bp" data-index="0">
            <div class="step-content-bp">
              <h2>Forward Pass</h2>
              <hr />
              <br />
              <p>
              During the <span class="bold">forward pass</span>, input data is 
              passed through the network layer by layer to <span class="bold">generate 
              a prediction</span>.
              <br /><br />
              At each step, the network <span class="bold">multiplies inputs by weights,
              adds them up</span>, and then applies an <span class="bold">activation 
              function</span> to decide the output.
              <br /><br />
              Looking at the results, we can see that the <span class="bold">decision 
              boundary</span> (the two-colored background) <span class="bold">isn’t 
              very accurate</span> right now.
              </p>
              <br />
              <button class="step-button" on:click={() => animation0()}
                >Replay Animation</button
              >
            </div>
          </div>
          <div class="step-bp" data-index="1">
            <div class="step-content-bp">
              <h2>Error Or Loss</h2>
              <hr />
              <br />
              <p>
              The <span class="bold">error (or loss)</span> tells us <span class="bold">how far off the model’s predictions are</span> from the actual answers.
              <br /><br />
              By <span class="bold">reducing this error</span>, the neural network gradually <span class="bold">learns to make better predictions</span>.
              <br /><br />
              In the animation, those <span class="bold">larger circles that don’t match the background color</span> represent <span class="bold">wrong predictions</span>.
              <br /><br />
              The goal of <span class="bold">backpropagation</span> is to <span class="bold">adjust the weights</span> so that these mistakes decrease over time.
              </p>
              <br />
              <button class="step-button" on:click={() => animation1()}
                >Replay Animation</button
              >
            </div>
          </div>
          <div class="step-bp" data-index="2">
            <div class="step-content-bp">
              <h2>Backward Pass</h2>
              <hr />
              <br />
              <p>
              In the <span class="bold">backward pass</span>, the network <span class="bold">goes back through itself</span> to fix its mistakes.
              <br /><br />
              Starting from the output, it <span class="bold">sends the error backward through each layer</span> and adjusts the <span class="bold">weights and biases</span> along the way.
              <br /><br />
              The goal is simple: <span class="bold">reduce the overall error</span> so the model performs better next time.
              <br /><br />
              (Behind the scenes, this uses gradients and calculus, but you can think of it as the network <span class="bold">learning from its mistakes step-by-step</span>.)
              <br /><br />
              In our example, the <span class="bold">thickness of the lines between neurons</span> represents the weights.
              As the model learns, these <span class="bold">weights change</span> to help reduce prediction errors.
              </p>
              <br />
              <button class="step-button" on:click={() => animation2()}
                >Replay Animation</button
              >
            </div>
          </div>
          <div class="step-bp" data-index="3">
            <div class="step-content-bp">
              <h2>BackPropagation</h2>
              <hr />
              <br />
              <p>
              Predictions <span class="bold">move forward through the network</span> during the forward pass,
              and errors <span class="bold">flow backward</span>, adjusting the weights along the way.
              <span class="bold">This entire process is called Backpropagation.</span>
              <br /><br />
              In simple terms, backpropagation is how a neural network <span class="bold">learns from its mistakes</span>.
              It repeatedly makes predictions, checks the error, and then <span class="bold">updates its weights</span> to improve.
              <br /><br />
              By doing these <span class="bold">forward and backward passes again and again</span>,
              the network gradually <span class="bold">gets better at making accurate predictions</span>.
              <br />
              </p>
              <br />
              <button class="step-button" on:click={() => restartAnimation3()}
                >Replay Animation</button
              >
            </div>
          </div>
          <div class="step-bp" data-index="4">
            <div class="step-content-bp">
              <h2>More BackPropagation</h2>
              <hr />
              <br />
              <p>
              Backpropagation doesn’t happen just once — it <span class="bold">runs again and again</span>.
              In real neural networks, this process can repeat <span class="bold">hundreds or even thousands of times</span>.
              <br /><br />
              To keep things simple, showing a few iterations here.
              <br /><br />
              <span class="bold">The important idea is this:</span> with each run, the network <span class="bold">updates its weights</span> in a way that <span class="bold">improves its performance</span>.
              <br /><br />
              You can actually see this happening — the <span class="bold">background regions (decision boundaries)</span> start to better match the <span class="bold">data points (circles)</span>, meaning the model is making more accurate predictions.
              </p>
              <br />
              <button class="step-button" on:click={() => restartAnimation4()}
                >Replay Animation</button
              >
            </div>
          </div>
        </div>
      </div>
    </section>
    <br />
    <h3 class="body-header">Backprop & Gradient Descent</h3>
    <hr />
    <p class="body-text">
      We’ve just seen how <span class="bold">backpropagation</span> helps a neural network
      <span class="bold">find the best set of weights</span> — meaning the ones that produce the <span class="bold">lowest error</span>.
      <br /><br />
      But it’s important to remember that this process is <span class="bold">not perfect</span>.
      Even simple neural networks can run into <span class="bold">various challenges during training</span>.
      <br /><br />
      Let’s explore some of these <span class="bold">common issues</span> next.
      <br /><br />
    </p>
    <br /><br /><br />
  </div>
</div>

<style>
  #backpropagation-section {
    padding-top: 5rem;
    padding-left: 1rem;
    /* background-color: var(--darksquidink); */
    color: var(--white);
    background: radial-gradient(
      ellipse at center,
      var(--darksquidink) 60%,
      var(--squidink) 100%
    );
  }
  .body-header,
  .body-text {
    color: var(--paper);
  }
  .step-button {
    cursor: pointer;
    padding: 10px 16px;
  }

  .step-button:hover {
    color: var(--bg);
    background-color: var(--squidink);
    border: 1px solid var(--bg);
  }

  section {
    padding-bottom: 5rem;
    /* background-color: var(--darksquidink); */
    color: var(--white);
    max-width: 1200px;
    margin: auto;
  }

  .scrolly-container-backprop {
    text-align: center;
    display: flex;
    margin-top: 0;
    padding-top: 0;
    flex-direction: row-reverse;
    padding-left: 1rem;
  }

  .charts-container-backprop {
    position: sticky;
    top: 25%;
    width: 70%;
    height: 50vh;
    margin-right: 2%;
    /* border: 2px solid green; */
    flex: 0 0 60%; /* This item will take up 70% of the container-backprop's width */
  }

  .steps-container-backprop {
    /* border: 2px solid red; */
    width: 100%;
  }

  .chart-holder-backprop {
    width: 100%;
    height: 100%;
    max-height: 750px;
  }

  .step-bp {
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
  .step-bp {
    height: 100vh;
  }

  .step-content-bp {
    text-align: left;
    font-size: var(--size-default);
    font-family: var(--font-light);
    padding-left: 1.5rem;
    /* background-color: var(--darksquidink); */
    padding: 20px;
    border: 5px solid white;
  }

  .step-content-bp > h2 {
    font-family: var(--font-heavy);
    text-transform: uppercase;
    font-size: var(--size-default);
    color: var(--paper);
  }

  .step-content-bp > p {
    font-size: var(--size-default);
    font-family: var(--font-light);
    color: var(--paper);
  }

  .step-content-bp > hr {
    width: 100%;
    margin: 5px auto;
    border: 1px solid var(--stone);
    opacity: 0.6;
  }

  hr {
    border: 1px solid var(--stone);
  }

  @media screen and (max-width: 950px) {
    .scrolly-container-backprop {
      display: block;
      top: 30%;
      width: 99%;
      padding-left: 0;
    }

    .charts-container-backprop {
      position: sticky;
      top: 25%;
      width: 100%;
      height: 50vh;
      margin-right: 0;
    }

    .step-bp {
      height: 120vh;
      padding: 0;
      padding-right: 0;
      margin-bottom: 50vh;
    }

    .step-content-bp {
      text-align: left;
      font-size: var(--size-default);
      font-family: var(--font-light);
      background-color: #161e2ddc;
      padding-left: 0;
      padding: 10px;
      line-height: 1.1;
      border: 3px solid white;
    }

    .steps-container-backprop {
      pointer-events: none;
    }
    .charts-container-backprop {
      top: 25%;
      width: 100%;
      height: 45vh;
      margin-right: 0%;
      flex: 0 0 100%;
    }
  }
</style>
