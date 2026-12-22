<!-- this is the second version after i figured out how to fix the paragraph wrapping  -->
<script lang="ts"> // belive me, ts is better than js
  const samples = [ // Store the paragraphs that users can practise typing.
    "Programming is not just about writing code. It is about solving problems, exploring ideas and building things that make life a little easier. Every great developer started with a simple line of code.", // First typing paragraph.
    
    "The best way to learn programming is to build something useful. Make mistakes, experiment with new ideas, read documentation and never stop being curious about how things work.", // Second typing paragraph.

    "Technology changes every day, but the fundamentals remain important. Learn how computers work, understand the tools you use and remember that good software starts with good thinking." // Third typing paragraph.
  ];

  let sampleIndex = $state(0); // Store the index of the currently selected paragraph.
  let text = $state(samples[0]); // Store the paragraph currently displayed to the user.
  let typed = $state(''); // Store everything the user has typed.
  let remaining = $state(60); // Store the number of seconds remaining.
  let started = $state(false); // Track whether the typing challenge has started.
  let finished = $state(false); // Track whether the typing challenge has finished.
  let typingInput: HTMLTextAreaElement; // Reference the textarea element using its TypeScript type.
  let interval: ReturnType<typeof setInterval>; // Store the timer ID so we can stop the interval later.

  let correct = $derived( // Calculate the number of correctly typed characters.
    [...typed].filter((char, i) => char === text[i]).length // Convert typed text into characters, keep matching characters, and count them.
  );

  let accuracy = $derived( // Calculate the typing accuracy as a percentage.
    typed.length ? Math.round(correct / typed.length * 100) : 100 // Divide correct characters by total typed characters, or return 100 if nothing was typed.
  );

  let wpm = $derived( // Calculate words per minute (WPM).
    Math.round(correct / 5 / Math.max((60 - remaining) / 60, 1 / 60)) // Estimate words using five characters per word and divide by elapsed minutes.
  );

  function finish() { // Define the function that ends the typing challenge.
    finished = true; // Update the reactive state to display the results screen.
    clearInterval(interval); // Stop the countdown timer.
  }

  function handleInput() { // Handle every change made to the typing textarea.
    if (!started && typed.length) { // Check whether typing has started and at least one character was entered.
      started = true; // Mark the challenge as started.
      interval = setInterval(() => { // Create a timer that executes its callback every second.
        remaining--; // Decrease the remaining time by one second.
        if (remaining <= 0) finish(); // Finish the challenge when the countdown reaches zero.
      }, 1000); // Set the interval duration to 1000 milliseconds (one second).
    }

    if (typed.length >= text.length) finish(); // Finish immediately when the user types the entire paragraph.
  }

  function reset() { // Define the function that resets the typing challenge.
    clearInterval(interval); // Stop any previously running countdown.
    sampleIndex = (sampleIndex + 1) % samples.length; // Move to the next paragraph and loop back to the first when necessary.
    text = samples[sampleIndex]; // Update the displayed paragraph using the selected index.
    typed = ''; // Clear the user's previous typing input.
    remaining = 60; // Restore the countdown to 60 seconds.
    started = false; // Mark the challenge as not started.
    finished = false; // Hide the results screen and show the typing area again.
    typingInput?.focus(); // Return keyboard focus to the textarea if the element exists.
  }
</script>

<svelte:head> <!-- Add metadata and document information to the HTML head. -->
  <title>TypeRush — Test your typing speed</title> <!-- Set the browser tab title. -->
  <meta name="description" content="Test your typing speed and accuracy." /> <!-- Provide a description for search engines. -->
</svelte:head> <!-- Close the Svelte head block. -->

<div class="min-h-screen bg-[#111827] px-5 text-gray-100"> <!-- Create the full-page dark background with horizontal padding and light text. -->

  <!-- Header -->
  <header class="mx-auto flex max-w-5xl items-center justify-between py-7"> <!-- Center the header and distribute its contents horizontally. -->
    <a href="/" class="text-2xl font-black tracking-tight"> <!-- Create the application logo as a link to the homepage. -->
      type<span class="text-lime-400">rush.</span> <!-- Display the logo with a lime-green accent. -->
    </a> <!-- Close the logo link. -->

    <button onclick={reset} class="rounded-lg border border-gray-700 px-4 py-2 text-sm text-gray-400 hover:text-lime-400"> <!-- Create a restart button that calls the reset function when clicked. -->
      ↻ Restart <!-- Display the restart icon and label. -->
    </button> <!-- Close the restart button. -->
  </header> <!-- Close the header. -->

  <main class="mx-auto max-w-4xl pt-12"> <!-- Center the main content and limit its maximum width. -->

    <!-- Introduction -->
    <div class="mb-12 text-center"> <!-- Create a centered introduction section with bottom spacing. -->
      <span class="rounded-full bg-lime-400/10 px-4 py-2 text-xs font-bold tracking-widest text-lime-400"> <!-- Style the small introductory badge. -->
        THE TYPING SPEED CHALLENGE <!-- Display the challenge label. -->
      </span> <!-- Close the introductory badge. -->

      <h1 class="mt-7 text-5xl font-black tracking-tight"> <!-- Create the main page heading. -->
        How fast can <span class="text-lime-400">you type?</span> <!-- Highlight the final words in lime green. -->
      </h1> <!-- Close the heading. -->

      <p class="mt-4 text-sm text-gray-400"> <!-- Style the introductory description. -->
        Focus, type, and see how fast your fingers can go. <!-- Explain the purpose of the application. -->
      </p> <!-- Close the description. -->
    </div> <!-- Close the introduction section. -->

    <!-- Statistics -->
    <div class="mb-8 grid grid-cols-3 gap-3 text-center"> <!-- Create a three-column grid for the typing statistics. -->
      {#each [{label:'WPM',value:wpm},{label:'ACCURACY',value:accuracy+'%'},{label:'TIME LEFT',value:remaining+'s'}] as stat} <!-- Loop through the statistics and expose each item as stat. -->
        <div class="rounded-xl border border-gray-800 bg-gray-900 p-5"> <!-- Create a separate card for each statistic. -->
          <p class="text-xs font-bold tracking-widest text-gray-500"> <!-- Style the statistic label. -->
            {stat.label} <!-- Display the current statistic's label. -->
          </p> <!-- Close the label paragraph. -->
          <p class="mt-3 text-3xl font-black text-lime-400"> <!-- Style the statistic's numerical value. -->
            {stat.value} <!-- Display the current statistic's value. -->
          </p> <!-- Close the value paragraph. -->
        </div> <!-- Close the statistic card. -->
      {/each} <!-- End the loop through the statistics. -->
    </div> <!-- Close the statistics grid. -->

    <!-- Typing area -->
    <section class="rounded-2xl border border-gray-800 bg-gray-900 p-7 md:p-10"> <!-- Create the main typing area with rounded corners and responsive padding. -->

      {#if finished} <!-- Check whether the challenge has finished. -->

        <!-- Results -->
        <div class="py-8 text-center"> <!-- Create a centered results section with vertical padding. -->
          <div class="text-5xl">🏁</div> <!-- Display a finishing flag emoji. -->

          <h2 class="mt-5 text-3xl font-black"> <!-- Create the results heading. -->
            Challenge complete! <!-- Display the completion message. -->
          </h2> <!-- Close the results heading. -->

          <p class="mt-3 text-gray-400"> <!-- Style the results description. -->
            Here's how you performed. <!-- Introduce the final statistics. -->
          </p> <!-- Close the results description. -->

          <div class="mt-8 flex justify-center gap-12"> <!-- Arrange the final statistics horizontally and center them. -->
            <div> <!-- Create the WPM result container. -->
              <p class="text-3xl font-black text-lime-400">{wpm}</p> <!-- Display the final words-per-minute score. -->
              <p class="mt-1 text-xs text-gray-500">WORDS / MIN</p> <!-- Label the WPM result. -->
            </div> <!-- Close the WPM result container. -->

            <div> <!-- Create the accuracy result container. -->
              <p class="text-3xl font-black text-lime-400">{accuracy}%</p> <!-- Display the final accuracy percentage. -->
              <p class="mt-1 text-xs text-gray-500">ACCURACY</p> <!-- Label the accuracy result. -->
            </div> <!-- Close the accuracy result container. -->
          </div> <!-- Close the final statistics container. -->

          <button onclick={reset} class="mt-9 rounded-xl bg-lime-400 px-8 py-3 font-bold text-gray-950 hover:bg-lime-300"> <!-- Create a button that starts another challenge. -->
            Try again ↗ <!-- Display the retry button label. -->
          </button> <!-- Close the retry button. -->
        </div> <!-- Close the results section. -->

      {:else} <!-- Otherwise, display the typing challenge. -->

        <div class="mb-7 flex items-center justify-between"> <!-- Arrange the typing instructions and challenge status horizontally. -->
          <span class="text-xs font-bold tracking-widest text-gray-500"> <!-- Style the typing instructions label. -->
            TYPE THE TEXT BELOW <!-- Tell the user what to do. -->
          </span> <!-- Close the instructions label. -->

          <span class="text-xs text-gray-500"> <!-- Style the challenge status. -->
            {started ? 'Challenge in progress' : '60 second challenge'} <!-- Display different text depending on whether typing has started. -->
          </span> <!-- Close the challenge status. -->
        </div> <!-- Close the instructions row. -->

        <!-- Wrapped text display -->
        <div class="relative cursor-text whitespace-pre-wrap break-words text-xl leading-[2.2] tracking-wide md:text-2xl" onclick={() => typingInput?.focus()}> <!-- Display the paragraph, preserve whitespace, wrap long words, and focus the textarea when clicked. -->
          {#each text.split('') as char, i} <!-- Split the paragraph into individual characters and loop through them with their indexes. -->
            <span class="{i < typed.length ? typed[i] === char ? 'text-lime-400' : 'text-red-400 bg-red-400/10 rounded' : i === typed.length ? 'border-l-2 border-lime-400 text-white' : 'text-gray-600'}">{char}</span> <!-- Color correct characters green, incorrect characters red, the current character white, and upcoming characters gray. -->
          {/each} <!-- End the loop through the paragraph characters. -->

          <textarea bind:this={typingInput} bind:value={typed} oninput={handleInput} disabled={finished} maxlength={text.length} aria-label="Type the displayed text here" class="absolute inset-0 h-full w-full resize-none opacity-0" spellcheck="false" autocomplete="off" autocapitalize="off"></textarea> <!-- Bind the textarea element and its value, handle typing events, prevent additional input after completion, and hide the actual input behind the styled text. -->
        </div> <!-- Close the typing text container. -->

        <div class="mt-8 border-t border-gray-800 pt-6 text-center"> <!-- Create a separator and centered instruction area below the typing text. -->
          <p class="text-sm text-gray-500"> <!-- Style the instruction message. -->
            {#if !started} <!-- Check whether the user has started typing. -->
              Click the text above and start typing to begin. <!-- Tell the user how to start the challenge. -->
            {:else} <!-- Display this message once typing has started. -->
              Keep going! You're doing great. <!-- Encourage the user during the challenge. -->
            {/if} <!-- End the conditional instruction block. -->
          </p> <!-- Close the instruction paragraph. -->
        </div> <!-- Close the instruction area. -->

      {/if} <!-- End the conditional results/typing display. -->
    </section> <!-- Close the main typing section. -->

    <!-- Footer -->
    <footer class="mt-8 flex justify-between text-xs text-gray-600"> <!-- Create a footer with two horizontally separated pieces of text. -->
      <span>© 2026 TypeRush</span> <!-- Display the copyright notice. -->
      <span>Speed is nothing without accuracy.</span> <!-- Display the application's closing motto. -->
    </footer> <!-- Close the footer -->

  </main> <!-- Close the main content -->
</div> <!-- Close the whole thing -->
