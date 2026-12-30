<p align="center">
  <img width="100%" src="./orbit.gif?v=blue" alt="A blue-white disk of light orbiting a black hole">
</p>

<h1 align="center">Taran Podala</h1>

<p align="center">
  <samp>COMPUTER VISION &nbsp; ✦ &nbsp; QUANTITATIVE FINANCE</samp>
</p>

<p align="center">
  <b>National finalist · Algo Trading Innovation Challenge · IIT Bombay Techfest</b><br>
  Computer science undergrad in India, specializing in AI and machine learning.
</p>

<p align="center">
  <a href="#selected-projects">Projects</a> &nbsp; / &nbsp;
  <a href="https://www.linkedin.com/in/taran-podala-720583334/">LinkedIn ↗</a> &nbsp; / &nbsp;
  <a href="https://github.com/tarannzaki?tab=repositories">Repositories ↗</a>
</p>

## Achievements

`TOP 50 NATIONALLY` &nbsp; `SOLO ENTRY` &nbsp; Delta Exchange × IIT Bombay Techfest

**When should a trading model refuse to make a prediction?**

I proposed Regime Guard, a risk monitor for people who copy trading strategies. It estimates the chance of an unusually large loss in the next hour. If today’s market looks too different from the strategy’s history, it withholds the forecast.

<details>
  <summary>How I designed the test</summary>
  <p>I defined a large loss as one above the 95th percentile of the strategy’s historical hourly losses. A nearest-neighbor check measures whether similar conditions have occurred often enough to make a forecast.</p>
  <p>I designed a walk-forward comparison across three strategies, each with no guard, a trailing stop, or Regime Guard. The measures were expected shortfall, maximum drawdown, and return after fees.</p>
</details>

## Selected projects

<p><b><a href="https://github.com/tarannzaki/image-forgery-detection-traditional">Image forensics</a></b><br>
Flags copy-paste edits in photos. Tested on 9,800 image pairs.</p>

<p><b><a href="https://github.com/tarannzaki/ParcelLens-SIH-2026">ParcelLens</a></b><br>
Turns aerial photos into maps of building footprints.</p>

<p><b><a href="https://github.com/tarannzaki/paysure">PaySure</a></b><br>
Checks a buyer’s UPI screenshot against the seller’s bank SMS.</p>

<p><b><a href="https://github.com/tarannzaki/shaadi-seating-solver">Shaadi Seating Solver</a></b><br>
Handles late RSVPs at a 400-person wedding with minimal seat changes.</p>

<details>
  <summary>Benchmarks and test methods</summary>
  <p><b>Image forensics</b> · I built the classical image-processing pipeline, covered by 39 unit tests. On CoMoFoD, median precision was 1.00 and median recall was 0.32. The dataset labels both the pasted region and its unchanged source. Comparing pixels alone misses the source, which put the median recall ceiling at 0.505 in my tests.</p>
  <p><b>ParcelLens</b> · For Smart India Hackathon 2026, I trained a U-Net and held out 36 adjacent tiles as one strip so neighboring views of the same buildings were less likely to appear in both training and validation. The model scored 0.69 F1 on that strip.</p>
</details>

## Tools

**Modeling** &nbsp; `Python` `PyTorch` `scikit-learn` `NumPy` `pandas`  
**Vision & maps** &nbsp; `OpenCV` `scikit-image` `Rasterio` `GeoPandas`  
**Workflow** &nbsp; `Git` `pytest` `Jupyter` `Streamlit`

---

<p><b>Outside of code</b> &nbsp; I have more hobbies than free time. I’m usually halfway through a book, I love to dance, and I’m always up for cricket, badminton, or a round of Valorant. I’ll happily rewatch <i>Limitless</i> or <i>The Devil’s Advocate</i>.</p>
