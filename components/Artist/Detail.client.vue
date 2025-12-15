<template>
  <BaseArtistDetail>
    <!-- <template #after>
      <section>
        <HeaderSection>
          <h1>More from LUKE</h1>
        </HeaderSection>

        <CollectionOverviewCard v-for="collection of COLLECTIONS" :key="collection.address + collection.symbol" >
          <Image v-if="collection.image" :src="collection.image" />

          <div class="text">
            <div v-if="collection.name || collection.symbol || collection.description">
              <h1 v-if="collection.name || collection.symbol">
                <span>{{ collection.name }}</span>
                <small v-if="collection.symbol">({{ collection.symbol }})</small>
              </h1>
              <p v-if="collection.description" class="collection-description">{{ collection.description }}</p>
            </div>

            <div v-if="collection.totalSupply" class="details">
              <p>{{ formatNumber(collection.totalSupply) }} {{ pluralize('token', collection.totalSupply) }} · Created at Block {{ collection.initBlock }}</p>
            </div>
          </div>

          <CardLink :to="collection.url">View {{ collection.name }} Collection</CardLink>
        </CollectionOverviewCard>
      </section>
    </template> -->
  </BaseArtistDetail>
</template>

<script setup>
import BaseArtistDetail from '@base/components/Artist/Detail.client.vue'

const COLLECTIONS = [
  {
    chain: '8453',
    address: '0x4CeBAb7f77DDB9B4C6a79De206b2655fC07376CD',
    name: 'Pepescapes',
    symbol: 'JKB',
    url: 'https://opensea.io/collection/pepescapes-by-jhekub?tab=items',
    image: 'https://i.seadn.io/s/primary-drops/0x4cebab7f77ddb9b4c6a79de206b2655fc07376cd/33010812:about:media:abee5b8a-176f-4984-a6a4-8916d30a0173.jpeg?auto=format&amp;dpr=1&amp;w=1080',
    initBlock: 18187313,
    totalSupply: 218,
  },
  {
    chain: 8453,
    address: '0xDfEdb7CD4a12A7B81f7dC9B7F622262a7EB2312b',
    name: 'RGB Punks',
    description: 'A canvas for creativity utilizing RGB and CMYK color models.',
    symbol: 'JKB',
    url: 'https://opensea.io/collection/rgb-punks-by-jhekub',
    image: 'https://i.seadn.io/s/primary-drops/0xdfedb7cd4a12a7b81f7dc9b7f622262a7eb2312b/32016295:about:media:be149ba9-0fda-418f-9dd3-f0c234a92b6f.png?auto=format&amp;dpr=1&amp;w=1080',
    initBlock: 13496992,
    totalSupply: 252,
  },
  {
    chain: 1,
    address: '0x6339e5E072086621540D0362C4e3Cea0d643E114',
    name: 'Set 023 Bricks',
    symbol: 'OPEPEN',
    url: 'https://opepen.art/sets/023',
    image: 'https://opepenai.nyc3.digitaloceanspaces.com/images/1a76d8ff-6c7e-487c-9ded-fd282aa9ba60.png',
    initBlock: 18207012,
    totalSupply: 80,
  },
  {
    chain: 8453,
    address: '0x55022626bEFA2675fE197b39C85b615ACb7813D3',
    name: 'Building Blocks',
    symbol: 'JKB',
    url: 'https://buildingblocks.art/',
    image: 'https://i.seadn.io/s/raw/files/d48fb24b013fc25d79e79568e05062bb.png?auto=format&dpr=1&w=1000',
    initBlock: 7564516,
    totalSupply: 4376,
  },
  {
    chain: 8453,
    address: '0x92314791cd6A5c5C48a79843c0836F67DB4a6b57',
    name: 'Relics',
    description: 'Relics are a series of 100 unique digital artifacts, each created using the Opepen geometry framework developed by Jack Butcher + Jalil.',
    symbol: 'JKB',
    url: 'https://opensea.io/collection/relicsbyjhekub',
    image: 'https://storage.googleapis.com/nftimagebucket/base/tokens/0x92314791cd6a5c5c48a79843c0836f67db4a6b57/preview/TVRjd05qY3hPRFUwTlE9PV83NA==.gif',
    initBlock: 9963280,
    totalSupply: 100,
  },
]
</script>

<style scoped>
section {
  display: grid;
  gap: var(--spacer);

  @media (--md) {
    gap: var(--spacer-lg);
  }
}

.collection-description {
  color: var(--muted); 
}
</style>
