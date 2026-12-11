# Python for chemists: lecture data and prompts

This repository holds the data and the AI prompts for the in-class demo. Follow along in Google Colab (colab.research.google.com) with any AI chatbot you like. Your AI will write slightly different code from the one on the screen, so your numbers may differ a little.

## 1. Load the data

Open a new Colab notebook and run this cell:

```
!wget https://github.com/muechlerlab/python-for-chemists-data/raw/main/kinetics_data.zip
!unzip -o -q kinetics_data.zip
```

This makes a folder called `kinetics_data` with 50 files. You can see it in the Files panel on the left. If the last line of the download says anything other than “saved”, the download failed: check your internet connection and run the cell again. Each file is one UV–Vis kinetics run: 10 runs at each of 5 temperatures (15, 20, 25, 30 and 35 °C). Each file has two columns, `time_s` (time in seconds) and `absorbance`. Some runs have problems, on purpose.

## 2. Optional: let the AI question you first

Paste this into your AI and answer its questions:

> I need to analyze 50 UV–Vis kinetics files to get an activation energy. Before you write any code, ask me questions one at a time until you understand what I need. Point out things I haven’t thought about, and explain why they matter.

If you don’t know an answer, ask:

> Why does that matter?

When you are done:

> We’re done. Write a prompt I can paste into a new chat that contains everything we decided.

Open a new chat, paste that prompt, and use it in place of the prompt in step 3. Check that it names the `kinetics_data` folder, the file names and the two columns; if not, add them.

## 3. Ask for the analysis

Paste this into your AI, then paste the code it returns into a Colab cell and run it:

> I have 50 CSV files from UV–Vis kinetics experiments in a folder called `kinetics_data` in Google Colab. Each file is named like `run_T25C_07.csv`, which means 25 °C, run 7. Each file has two columns, `time_s` and `absorbance`. The absorbance decays exponentially toward a baseline.
>
> Write Python code for Google Colab that does three things:
> 1. Fits each run to A(t) = A0·exp(−k·t) + A∞ and records k.
> 2. Checks every run for problems, such as missing values, impossible absorbance values, too few points, failed or poor fits, and rate constants far from the other runs at the same temperature. Print a table of the runs with problems and say why each one was flagged.
> 3. Makes an Arrhenius plot (ln k against 1/T) from all runs, with flagged runs in a different colour, and reports the activation energy in kJ/mol.
>
> Put a variable called `DROP_FLAGGED` near the top so I can rerun the analysis without the flagged runs. Add short comments that explain each step.

## 4. Redo without the bad runs

Set `DROP_FLAGGED = True` in the code and run it again, or ask:

> Now drop the flagged runs and redo the Arrhenius plot and the activation energy.

How much did the activation energy change? Compare with your neighbours. Everyone should get about the same answer without the flagged runs. With all 50 runs, answers differ, because each AI handles the impossible values in a different way. Ask your AI what its code did with them.

## 5. Ask the AI to explain

Ask these in the same chat as your code, so the AI knows which code you mean.

> Explain what each block of this code does, in plain language, as if to a chemistry student who has never programmed.

> Why do we plot ln k against 1/T instead of k against T?

> Why did you fit the exponential directly instead of fitting a straight line to ln(absorbance)?

## 6. For fun: a solar system

> Write Python code for Google Colab that simulates the Sun, Mercury, Venus, Earth, Mars and Jupiter in 2D, with their real masses and distances and Newton’s law of gravity. Plot the orbits and make an animation.

Then try, in the same chat:

> Change the force so it falls off as 1/r³ instead of 1/r², and keep it equal to Newton’s force at 1 AU. Run it again.

> Go back to Newton’s law, and send a star with the mass of the Sun through the system at about 24 km/s, passing a few AU from the Sun. Run it for 16 years.

## 7. Your own topic

Fill in the brackets:

> I just learned about [topic] in [course]. I understand the idea but have no feel for it. Ask me a few questions about what I already know, suggest a small simulation that would build my intuition, then write Python code for Google Colab with settings I can change.
