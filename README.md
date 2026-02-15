<!DOCTYPE html>
<html lang="es" class="scroll-smooth">
    <!-- Floating Hearts Background -->
    <div id="hearts-container" class="fixed inset-0 overflow-hidden pointer-events-none z-0"></div>
    <!-- MUSIC PLAYER -->
    <div class="fixed bottom-6 right-6 z-50">
        <button id="musicToggle" class="glass-romantic p-4 rounded-full shadow-lg border-2 border-rose-200 text-rose-500 hover:scale-110 transition-transform focus:outline-none">
            <svg id="playIcon" xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polygon points="5 3 19 12 5 21 5 3"></polygon></svg>
            <svg id="pauseIcon" class="hidden" xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="6" y="4" width="4" height="16"></rect><rect x="14" y="4" width="4" height="16"></rect></svg>
        </button>
        <audio id="bgMusic" loop>
            <source src="assets/music.mp3" type="audio/mpeg">
            Your browser does not support the audio element.
        </audio>
    </div>
    <!-- HERO SECTION -->
    <header id="inicio" class="relative min-h-screen flex items-center justify-center p-6 bg-romantic overflow-hidden">
        <div class="max-w-4xl w-full text-center z-10 fade-in">
</body>
</html>
