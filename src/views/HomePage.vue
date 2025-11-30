<template>
  <ion-page>
    <ion-content :fullscreen="true">
      <ion-header collapse="condense">
        <ion-toolbar>
          <ion-title size="large">Blank</ion-title>
        </ion-toolbar>
      </ion-header>

      <div id="container" class="relative w-full h-full flex flex-col p-2">
        <div class="m-auto">
          <AppButton
            :label="isLoading ? 'Loading...' : 'Refresh'"
            @click="refreshCoinData"
          />
        </div>

        <AppCoin ref="coinRef" />
      </div>
    </ion-content>
  </ion-page>
</template>

<script setup lang="ts">
import AppButton from "@/components/AppButton.vue";
import AppCoin from "@/components/AppCoin.vue";
import {
  IonContent,
  IonHeader,
  IonPage,
  IonTitle,
  IonToolbar,
} from "@ionic/vue";
import { ref } from "vue";

const coinRef = ref<any>(null);

const isLoading = ref(false);

const refreshCoinData = async () => {
  isLoading.value = true;

  await coinRef.value.fetchData();

  isLoading.value = false;
};
</script>

<style scoped></style>
