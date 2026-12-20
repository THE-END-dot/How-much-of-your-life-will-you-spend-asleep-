<!DOCTYPE html>
<html>
  <head>
    <title>How much of your life will you spend asleep?</title>
    <style>
      .pizza {
        display: inline-block;
        width: 30px;
        height: 30px;
        background: #ffffff;
        border: 3px solid #000000;
      }

    
      .pizza.filled {
        background: #008cff;
      }
    </style>
  </head>
  <body>
    <h1>How much of your life will you spend asleep?</h1>
    <input type="range" id="size" min="0" max="24" value="10">
    <p>Hours of sleep: <span id="sizeLabel">10</span> hours</p>
    <p>Boxes of Years:</p>
    <div class="pizza"></div>
<div class="pizza"></div>
<div class="pizza"></div>
<div class="pizza"></div>
<div class="pizza"></div>
<div class="pizza"></div>
<div class="pizza"></div>
<div class="pizza"></div>
<div class="pizza"></div>
<div class="pizza"></div>
<div class="pizza"></div>
<div class="pizza"></div>
<div class="pizza"></div>
<div class="pizza"></div>
<div class="pizza"></div>
<div class="pizza"></div>
<div class="pizza"></div>
<div class="pizza"></div>
<div class="pizza"></div>
<div class="pizza"></div>
<div class="pizza"></div>
<div class="pizza"></div>
<div class="pizza"></div>
<div class="pizza"></div>
<div class="pizza"></div>
<div class="pizza"></div>
<div class="pizza"></div>
<div class="pizza"></div>
<div class="pizza"></div>
<div class="pizza"></div>
<div class="pizza"></div>
<div class="pizza"></div>
<div class="pizza"></div>
<div class="pizza"></div>
<div class="pizza"></div>
<div class="pizza"></div>
<div class="pizza"></div>
<div class="pizza"></div>
<div class="pizza"></div>
<div class="pizza"></div>
<div class="pizza"></div>
<div class="pizza"></div>
<div class="pizza"></div>
<div class="pizza"></div>
<div class="pizza"></div>
<div class="pizza"></div>
<div class="pizza"></div>
<div class="pizza"></div>
<div class="pizza"></div>
<div class="pizza"></div>
<div class="pizza"></div>
<div class="pizza"></div>
<div class="pizza"></div>
<div class="pizza"></div>
<div class="pizza"></div>
<div class="pizza"></div>
<div class="pizza"></div>
<div class="pizza"></div>
<div class="pizza"></div>
<div class="pizza"></div>
<div class="pizza"></div>
<div class="pizza"></div>
<div class="pizza"></div>
<div class="pizza"></div>
<div class="pizza"></div>
<div class="pizza"></div>
<div class="pizza"></div>
<div class="pizza"></div>
<div class="pizza"></div>
<div class="pizza"></div>
<div class="pizza"></div>
<div class="pizza"></div>
<div class="pizza"></div>
<div class="pizza"></div>
<div class="pizza"></div>
<div class="pizza"></div>
<div class="pizza"></div>
<div class="pizza"></div>
<div class="pizza"></div>
    

    <div class="sleep-result">
      <p>Years spent sleeping:</p>
      <p>"Hours spent sleeping divided by 24, multiplied by 80 years (life expectancy)"</p>
      <h1 id="yearsResult">33.3</h1>
      <p id="sleepMessage"></p>
    </div>


    

    <script>
      const slider = document.getElementById("size");
      const sizeLabel = document.getElementById("sizeLabel");
      const boxes = document.querySelectorAll(".pizza");
      const yearsResult = document.getElementById("yearsResult");
      const sleepMessage = document.getElementById("sleepMessage");

      function updateBoxes() {
        const hours = Number(slider.value);

        sizeLabel.textContent = hours;

        const years = (80 * hours) / 24;

        boxes.forEach((box, index) => {
          const fill = Math.min(100, Math.max(0, (years - index) * 100));

          box.style.background = `linear-gradient(
            to right,
            #008cff ${fill}%,
            #ffffff ${fill}%
          )`;
        });

        yearsResult.textContent = years.toFixed(1);
        sleepMessage.textContent =
          `At ${hours} ${hours === 1 ? "hour" : "hours"} a night, you would spend about ${years.toFixed(1)} years sleeping!`;
      }

      slider.addEventListener("input", updateBoxes);
      updateBoxes();
    </script>
  </body>
</html>
