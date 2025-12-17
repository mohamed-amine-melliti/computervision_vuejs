<script setup lang="ts">
import { Vitar } from '../lib/index'
const showCam = ref(false)
const showMesh = ref(true)
const mediaPipe = ref(true)
const model = ref<boolean | string>(true)
const zIndex = ref(100)
const scale = ref(2)
const offsetX = ref(0)
const offsetY = ref(0)
const models = ['Haru', 'Hiyori', 'Mark', 'Natori', 'Rice']
const setModel = (name: string) => {
  model.value = `https://raw.githubusercontent.com/Live2D/CubismWebSamples/develop/Samples/Resources/${name}/${name}.model3.json`
  if (name === 'Rice')
    offsetX.value = -20
  else
    offsetX.value = 0
}
</script>

<template>
  <main font-sans p="x-4 y-10" text="center gray-700 dark:gray-200">
    <vitar
      :show-mesh="showMesh" :z-index="zIndex" :show-cam="showCam" :model="model"
      :media-pipe="mediaPipe" :display="{ scale, offsetX, offsetY }"
    />

    <div class="controls-left">
      <button class="btn" @click="showCam = !showCam">إظهار الكاميرا</button>
      <button class="btn" @click="showMesh = !showMesh">إظهار الشبكة</button>
    </div>

    <div class="controls-right">
      <div>
        <button v-for="name in models" :key="name" class="btn" style="margin-left:8px" @click="setModel(name)">{{ name }}</button>
      </div>
      <div style="margin-top:8px; display:flex; flex-direction:column; gap:8px; align-items:flex-end;">
        <div>
          <button class="btn" style="margin-left:8px" @click="scale++">تكبير</button>
          <button class="btn" style="margin-left:8px" @click="scale--">تصغير</button>
        </div>
        <div>
          <button class="btn" style="margin-left:8px" @click="offsetX++">يمين</button>
          <button class="btn" style="margin-left:8px" @click="offsetX--">يسار</button>
        </div>
        <div>
          <button class="btn" style="margin-left:8px" @click="offsetY++">أعلى</button>
          <button class="btn" style="margin-left:8px" @click="offsetY--">أسفل</button>
        </div>
      </div>
    </div>
  </main>
</template>

<style>
</style>
