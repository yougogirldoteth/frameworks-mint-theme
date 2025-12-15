<template>
  <article class="collection-overview-card">
    <slot :collection="collection">
      <Image v-if="collection.image" :src="collection.image" :alt="collection.name" />

      <div class="text">
        <div v-if="collection.name || collection.symbol || collection.description">
          <h1 v-if="collection.name || collection.symbol">
            <span>{{ collection.name }}</span>
            <small v-if="collection.symbol">({{ collection.symbol }})</small>
          </h1>
          <p v-if="collection.description">{{ shortDescription }}</p>
        </div>

        <div class="details">
          <p>{{ collection.latestTokenId }} {{ $t('tokens', Number(collection.latestTokenId)) }} · {{ $t('collection.created_at_block')}} {{ collection.initBlock }}</p>
        </div>
      </div>

      <CardLink
        :to="{ name: 'id-collection', params: { id: collection.owner, collection: collection.address } }"
        :title="`View ${collection.name}`"
      />
    </slot>
  </article>
</template>

<script setup lang="ts">
const { collection } = defineProps<{
  collection: Collection
}>()

const shortDescription = computed(() => shortString(collection.description, 40, 30))
</script>

<style>
article.collection-overview-card {
  position: relative;
  display: grid;
  margin-top: 2rem;
  margin-bottom: 2rem;
  padding: var(--spacer);
  gap: var(--spacer);
  transition: all var(--speed);
  background: var(--card-background);

  &::before {
    content: "";
    position: absolute;
    top: 0;
    bottom: 0;
    left: -15px;
    right: -15px;
    border-top: var(--border-width) solid var(--border-color);
    border-bottom: var(--border-width) solid var(--border-color);
    pointer-events: none;
    z-index: 1;
  }

  &::after {
    content: "";
    position: absolute;
    top: -15px;
    bottom: -15px;
    left: 0;
    right: 0;
    border-left: var(--border-width) solid var(--border-color);
    border-right: var(--border-width) solid var(--border-color);
    pointer-events: none;
    z-index: 1;
  }

  &:has(> a:--highlight) {
    background: var(--card-background-highlight);
    border-color: var(--card-border-color-highlight);
  }

  @media (--sm) {
    &:has(> .image) {
      grid-template-columns: 20% 1fr;
    }
  }

  img {
    width: 100%;
  }

  .text {
    display: flex;
    flex-direction: column;
    justify-content: center;
    gap: var(--spacer-sm);

    > div {
      display: grid;
      gap: var(--spacer-sm);
    }

    > .details {
      color: var(--muted);
    }

    h1 {
      span {
        &:after {
          content: ' ';
        }
      }

      small {
        color: var(--color);
        font-size: var(--font-base);
      }
    }
  }
}
</style>
