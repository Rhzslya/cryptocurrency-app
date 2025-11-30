<template>
  <div class="relative p-4">
    <p v-if="!data">Loading...</p>
    <div class="grid grid-cols-1 md:grid-cols-2 xl:grid-cols-3" v-else>
      <div
        class="bg-orange-100 border border-orange-300"
        v-for="coin in data"
        :key="coin.id"
      >
        <table class="w-full h-full text-left table-fixed">
          <thead>
            <tr>
              <th class="p-2 w-20">Rank</th>
              <th class="p-2 w-32">{{ coin.name }}</th>
              <th class="p-2 w-20">USD</th>
            </tr>
          </thead>

          <tbody>
            <tr>
              <td class="p-2 w-20">{{ coin.rank }}</td>
              <td class="p-2 w-32">{{ coin.symbol }}</td>
              <td class="p-2 w-20">{{ coin.price_usd }}</td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { dataCoin } from "@/utils/Type";
import axios from "axios";
import { onMounted, ref } from "vue";

const data = ref<dataCoin[] | null>(null);

const fetchData = async () => {
  try {
    data.value = null;

    const response = await axios.get("https://api.coinlore.net/api/tickers/");

    data.value = response.data.data;

    console.log(data.value);
  } catch (error) {
    console.error(error);
  }
};

onMounted(fetchData);

defineExpose({ fetchData });
</script>
