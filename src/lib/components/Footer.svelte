<script lang="ts">
  import bosaiNetworkLogo from '#lib/assets/bosainetwork-logo-dark.svg';
</script>

<footer
  class="flex w-full flex-col items-start gap-3 border-t border-base-300 bg-base-200 p-4 shadow md:p-6"
>
  <span class="text-sm text-base-content/60 sm:text-center">
    EQMonitor is developed by
    <a href="https://github.com/YumNumm" class="btn-link"
      >Ryotaro Onoue(aka. もぐもぐ)</a
    >.
  </span>
  <div class="flex items-center gap-3 py-2 text-sm text-base-content/60">
    <span>powered by</span>
    <a href="https://bosai.network">
      <img
        src={bosaiNetworkLogo}
        alt="BosaiNetwork"
        width="149"
        height="28"
        class="h-7 w-auto"
      />
    </a>
  </div>
  <ul
    class="flex flex-wrap items-center text-sm font-medium text-base-content/60"
  >
    <li>
      <a href="/privacy_policy" class="me-4 hover:underline md:me-6"
        >プライバシーポリシー</a
      >
    </li>
    <li>
      <a href="/term_of_service" class="me-4 hover:underline md:me-6"
        >利用規約</a
      >
    </li>
    <li>
      <a href="/guideline" class="me-4 hover:underline md:me-6"
        >ガイドライン対応状況</a
      >
    </li>
    <li>
      <a href="/faq" class="me-4 hover:underline md:me-6">よくある質問</a>
    </li>
    <li>
      <a href="/asctl" class="me-4 hover:underline md:me-6"
        >特定商取引法に基づく表記</a
      >
    </li>
    <li><a href="/contact" class="hover:underline">お問い合わせ</a></li>
  </ul>
</footer>
