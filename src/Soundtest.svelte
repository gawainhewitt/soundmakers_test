<script>
  import { onMount } from 'svelte';
  let audioContext;
  let message = '';

  onMount(() => {
    try {
      audioContext = new (window.AudioContext || window.webkitAudioContext)();
      message = 'Web Audio API supported!';
    } catch (error) {
      console.error('Web Audio API not supported:', error);
      message = 'Web Audio API not supported on this device.';
    }
  });

  function playSound() {
    if (!audioContext) return;
    const oscillator = audioContext.createOscillator();
    oscillator.connect(audioContext.destination);
    oscillator.type = 'sine';
    oscillator.frequency.setValueAtTime(440, audioContext.currentTime); // A4 note
    oscillator.start();
    oscillator.stop(audioContext.currentTime + 1); // Play for 1 second
  }
</script>

<p>{message}</p>
<button on:click={playSound}>
  Play Sound
</button>

<style>
  button {
    padding: 10px 20px;
    font-size: 16px;
    background-color: #4CAF50; /* Green */
    color: white;
    border: none;
    border-radius: 5px;
    cursor: pointer;
  }

  button:hover {
    background-color: #45a049;
  }
</style>