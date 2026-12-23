<script lang="ts">
  import Container from './Container.svelte';

  const notices = [
    {
      title: '開発元について',
      description:
        'EQMonitorは、気象庁、防災科学技術研究所、その他の政府機関とは無関係に開発しています。これらの機関へのお問い合わせはお控えください。',
    },
    {
      title: '緊急地震速報について',
      description:
        '震源・予想震度・到達予想時刻は、気象庁が発表した電文の内容をそのまま表示しています。EQMonitorが独自に予想したものではありません。',
    },
    {
      title: '強震モニタについて',
      description:
        '強震モニタは、防災科学技術研究所が提供するWebサービスです。観測値はノイズなどにより変動するため、参考値としてご利用ください。',
    },
  ];
</script>

<Container>
  <section aria-labelledby="notice-heading" class="pb-12">
    <h2 id="notice-heading" class="mb-6 text-center text-xl font-bold">
      ご利用にあたって
    </h2>
    <dl class="mx-auto max-w-3xl space-y-4 text-sm leading-relaxed">
      {#each notices as notice (notice.title)}
        <div>
          <dt class="font-bold">{notice.title}</dt>
          <dd class="text-base-content/70">{notice.description}</dd>
        </div>
      {/each}
    </dl>
  </section>
</Container>
