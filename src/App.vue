<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from 'vue';
import { PenTool, Eraser, Trash2, Copy, Check } from 'lucide-vue-next';

// --- STATE ---
const GRID_SIZE = 16;
// Create an array of 256 (16x16) empty pixels
const pixels = ref<string[]>(Array(GRID_SIZE * GRID_SIZE).fill('transparent'));

const currentColor = ref('#00ff9d'); // Default neon green
const isDrawing = ref(false);
const activeTool = ref<'draw' | 'erase'>('draw');
const copied = ref(false);

// Pre-defined palette for a retro feel
const palette = [
  '#000000', '#ffffff', '#ff0055', '#00ff9d', 
  '#00b8ff', '#ffb800', '#8b5cf6', '#ec4899'
];

// --- LOGIC ---
const paintPixel = (index: number) => {
  if (activeTool.value === 'draw') {
    pixels.value[index] = currentColor.value;
  } else {
    pixels.value[index] = 'transparent';
  }
};

// Drag-to-draw mechanics
const startDrawing = (index: number) => {
  isDrawing.value = true;
  paintPixel(index);
};

const drawOnEnter = (index: number) => {
  if (isDrawing.value) {
    paintPixel(index);
  }
};

const stopDrawing = () => {
  isDrawing.value = false;
};

const clearGrid = () => {
  if (confirm('Erase entire canvas?')) {
    pixels.value = Array(GRID_SIZE * GRID_SIZE).fill('transparent');
  }
};

// --- THE MAGIC COMPILER ---
// This computed property watches the grid. Every time a pixel changes,
// it recalculates the exact CSS box-shadow string instantly.
const generatedCSS = computed(() => {
  const shadows: string[] = [];
  
  pixels.value.forEach((color, index) => {
    if (color !== 'transparent') {
      // Calculate X and Y position based on the index
      const x = (index % GRID_SIZE) * 10; 
      const y = Math.floor(index / GRID_SIZE) * 10;
      // Format: X Y blur spread color
      shadows.push(`${x}px ${y}px 0 ${color}`);
    }
  });

  // If grid is empty, return a blank shadow so CSS doesn't break
  return shadows.length > 0 ? shadows.join(',\n    ') : '0 0 0 transparent';
});

// Full CSS Code string for the output box
const cssCodeString = computed(() => {
  return `.pixel-art {
  width: 10px;
  height: 10px;
  background: transparent;
  box-shadow: 
    ${generatedCSS.value};
}`;
});

// Copy to clipboard
const copyCode = async () => {
  await navigator.clipboard.writeText(cssCodeString.value);
  copied.value = true;
  setTimeout(() => copied.value = false, 2000);
};

// Global mouse up listener to stop drawing if user drags outside the grid
onMounted(() => window.addEventListener('mouseup', stopDrawing));
onUnmounted(() => window.removeEventListener('mouseup', stopDrawing));
</script>

<template>
  <div class="min-h-screen flex items-center justify-center p-8 font-sans selection:bg-cyan-500 selection:text-white">
    
    <div class="max-w-6xl w-full grid grid-cols-1 lg:grid-cols-12 gap-8">
      
      <div class="lg:col-span-7 bg-slate-800 p-6 rounded-2xl shadow-xl border border-slate-700">
        
        <div class="flex justify-between items-center mb-6">
          <h1 class="text-2xl font-black tracking-widest text-transparent bg-clip-text bg-gradient-to-r from-cyan-400 to-emerald-400">
            PIXEL<span class="text-white">FORGE</span>
          </h1>
          
          <div class="flex gap-2 bg-slate-900 p-1.5 rounded-lg border border-slate-700">
            <button 
              @click="activeTool = 'draw'"
              :class="activeTool === 'draw' ? 'bg-slate-700 text-cyan-400' : 'text-slate-400 hover:text-white'"
              class="p-2 rounded-md transition-all"
              title="Draw (Pen)"
            >
              <PenTool class="w-5 h-5" />
            </button>
            <button 
              @click="activeTool = 'erase'"
              :class="activeTool === 'erase' ? 'bg-slate-700 text-pink-400' : 'text-slate-400 hover:text-white'"
              class="p-2 rounded-md transition-all"
              title="Erase"
            >
              <Eraser class="w-5 h-5" />
            </button>
            <div class="w-px bg-slate-700 mx-1"></div>
            <button 
              @click="clearGrid"
              class="p-2 text-slate-400 hover:text-red-400 transition-all rounded-md"
              title="Clear Canvas"
            >
              <Trash2 class="w-5 h-5" />
            </button>
          </div>
        </div>

        <div class="flex items-center gap-3 mb-6">
          <div 
            v-for="color in palette" 
            :key="color"
            @click="currentColor = color; activeTool = 'draw'"
            class="w-8 h-8 rounded-full cursor-pointer border-2 transition-transform hover:scale-110"
            :class="currentColor === color && activeTool === 'draw' ? 'border-white scale-110 shadow-lg' : 'border-slate-600'"
            :style="{ backgroundColor: color }"
          ></div>
          <div class="w-px h-8 bg-slate-700 mx-2"></div>
          <input 
            type="color" 
            v-model="currentColor" 
            @focus="activeTool = 'draw'"
            class="w-8 h-8 cursor-pointer rounded bg-transparent border-0 p-0"
          >
        </div>

        <div class="flex justify-center bg-slate-900 p-4 rounded-xl border border-slate-700 overflow-hidden cursor-crosshair">
          <div 
            class="grid bg-slate-800"
            style="grid-template-columns: repeat(16, 24px); grid-template-rows: repeat(16, 24px); gap: 1px; border: 1px solid #334155;"
            @mouseleave="stopDrawing"
          >
            <div
              v-for="(color, index) in pixels"
              :key="index"
              @mousedown="startDrawing(index)"
              @mouseenter="drawOnEnter(index)"
              class="w-6 h-6 transition-colors duration-75"
              :style="{ backgroundColor: color === 'transparent' ? 'transparent' : color }"
            ></div>
          </div>
        </div>

      </div>

      <div class="lg:col-span-5 flex flex-col gap-6">
        
        <div class="bg-slate-800 p-6 rounded-2xl shadow-xl border border-slate-700 flex flex-col items-center justify-center">
          <h2 class="text-xs font-bold text-slate-400 tracking-widest mb-8 self-start uppercase">Live CSS Preview</h2>
          <div class="w-64 h-64 flex items-center justify-center border-2 border-dashed border-slate-600 rounded-lg overflow-hidden bg-slate-900">
            <div 
              class="relative transform scale-[1.5]"
              :style="{
                width: '10px',
                height: '10px',
                background: 'transparent',
                boxShadow: generatedCSS
              }"
            ></div>
          </div>
        </div>

        <div class="bg-slate-800 p-6 rounded-2xl shadow-xl border border-slate-700 flex-1 flex flex-col">
          <div class="flex justify-between items-center mb-4">
            <h2 class="text-xs font-bold text-slate-400 tracking-widest uppercase">Generated CSS</h2>
            <button 
              @click="copyCode"
              class="flex items-center gap-2 text-xs font-bold px-3 py-1.5 rounded-lg transition-all"
              :class="copied ? 'bg-emerald-500/20 text-emerald-400' : 'bg-slate-700 text-slate-300 hover:bg-slate-600 hover:text-white'"
            >
              <component :is="copied ? Check : Copy" class="w-4 h-4" />
              {{ copied ? 'COPIED!' : 'COPY CSS' }}
            </button>
          </div>
          <div class="relative flex-1 bg-slate-950 rounded-xl border border-slate-700 overflow-hidden">
            <textarea 
              readonly
              :value="cssCodeString"
              class="absolute inset-0 w-full h-full p-4 bg-transparent text-emerald-400 font-mono text-sm resize-none focus:outline-none"
            ></textarea>
          </div>
        </div>

      </div>
      
    </div>
  </div>
</template>

<style>
/* Remove standard scrollbars for a cleaner look */
textarea::-webkit-scrollbar {
  width: 8px;
}
textarea::-webkit-scrollbar-track {
  background: #020617; 
}
textarea::-webkit-scrollbar-thumb {
  background: #334155; 
  border-radius: 4px;
}
textarea::-webkit-scrollbar-thumb:hover {
  background: #475569; 
}
</style>