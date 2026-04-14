# Delete All Your Tweets — Browser Console Script

A robust JavaScript snippet that deletes all your tweets (and undoes your reposts) directly from the X (Twitter) web interface. No API keys, no third-party services, no installation — just paste it into your browser's DevTools console.

> ⚠️ **This action is irreversible.** Once a tweet is deleted, it's gone. Download your X archive first if you want a backup (`Settings → Your account → Download an archive of your data`).

---

## Features

- 🌍 **Language-agnostic** — works with X in English, Turkish, Spanish, German, French, Portuguese, Italian, Dutch, Japanese, Korean, Arabic, and more
- 🔁 **Handles reposts/retweets** — detects and undoes them properly
- 📌 **Skips pinned tweets** (configurable)
- 🆔 **Tweet-ID based deduplication** — immune to X's virtualized list quirks
- 🎲 **Randomized delays** — humanized timing to avoid rate limits
- 🔄 **Retry logic** — retries failed deletions up to 3 times
- 🛑 **Safety stop** — halts after 10 consecutive failures (likely rate limit)
- 🔍 **Dry-run mode** — test what would be deleted without actually deleting
- 📊 **Live stats** — tracks deletions, unretweets, failures, and elapsed time
- ⏸️ **Graceful stop** — stop anytime with a single console command

---

## Quick Start

1. Log in to [x.com](https://x.com) in your browser (Chrome or Firefox recommended).
2. Navigate to your **profile's Posts tab**: `x.com/your_username`.
3. Scroll to the top of the page.
4. Open DevTools Console:
   - **Windows / Linux:** `F12` or `Ctrl + Shift + J`
   - **macOS:** `Cmd + Option + J`
5. If Chrome shows a self-XSS warning, type `allow pasting` and press Enter.
6. Paste the [script](#the-script) below and press Enter.
7. **Keep the tab visible** — do not minimize, switch to another tab, or let the screen sleep. Background tabs get throttled by the browser and the script will stall.

### First run: Dry-run mode (recommended)

Before doing anything destructive, replace the last line of the script with:

```javascript
deleteAllTweets({ dryRun: true }).catch(err => console.error(err));
```

This logs everything the script *would* delete without actually touching your tweets. Verify the output, then run for real.

### Real run

```javascript
deleteAllTweets().catch(err => console.error(err));
```

### Safer, slower run (recommended for large accounts)

```javascript
deleteAllTweets({
  minDelay: 3000,
  maxDelay: 5000,
  betweenActions: 8000
}).catch(err => console.error(err));
```

### Stop the script

In a new console line:

```javascript
window.__stopDelete = true;
```

---

## Configuration

All options are optional. Defaults shown below:

| Option | Default | Description |
|---|---|---|
| `minDelay` | `2000` | Minimum delay between tweets (ms) |
| `maxDelay` | `3500` | Maximum delay between tweets (ms) |
| `betweenActions` | `6000` | Cooldown after a successful delete/unretweet (ms) |
| `scrollWait` | `4000` | Wait after scrolling for new tweets to load (ms) |
| `maxRetries` | `3` | Retry attempts per failed tweet |
| `maxConsecutiveFails` | `10` | Abort after this many consecutive failures |
| `dryRun` | `false` | If `true`, only logs — does not delete anything |
| `skipPinned` | `true` | Skip your pinned tweet |

Example with all options:

```javascript
deleteAllTweets({
  minDelay: 3000,
  maxDelay: 5000,
  betweenActions: 8000,
  scrollWait: 5000,
  maxRetries: 5,
  maxConsecutiveFails: 15,
  dryRun: false,
  skipPinned: true,
});
```

---

## The Script

```javascript
const deleteAllTweets = async (options = {}) => {
  const config = {
    minDelay: 2000,
    maxDelay: 3500,
    betweenActions: 6000,
    scrollWait: 4000,
    maxRetries: 3,
    maxConsecutiveFails: 10,
    dryRun: false,
    skipPinned: true,
    ...options,
  };

  const selectors = {
    tweet: '[data-testid="tweet"]',
    caret: '[data-testid="caret"]',
    menuItem: '[role="menuitem"]',
    deleteConfirm: '[data-testid="confirmationSheetConfirm"]',
    unretweet: '[data-testid="unretweet"]',
    unretweetConfirm: '[data-testid="unretweetConfirm"]',
    deleteMenuItem: '[data-testid="Dropdown_Delete"]',
    socialContext: '[data-testid="socialContext"]',
  };

  // Multi-language keyword dictionaries.
  // Add your language here if it's missing — PRs welcome!
  const i18n = {
    delete: [
      // English
      'delete', 'delete post', 'delete tweet',
      // Turkish
      'sil', "tweet'i sil", 'gönderiyi sil', 'postayı sil',
      // Spanish
      'eliminar', 'eliminar post', 'eliminar tweet', 'borrar',
      // Portuguese
      'excluir', 'excluir post', 'apagar', 'apagar tweet',
      // French
      'supprimer', 'supprimer le post', 'supprimer le tweet',
      // German
      'löschen', 'post löschen', 'tweet löschen',
      // Italian
      'elimina', 'elimina post', 'elimina tweet',
      // Dutch
      'verwijderen', 'post verwijderen', 'tweet verwijderen',
      // Japanese
      '削除', 'ポストを削除', 'ツイートを削除',
      // Korean
      '삭제', '게시물 삭제', '트윗 삭제',
      // Arabic
      'حذف', 'حذف المنشور', 'حذف التغريدة',
      // Russian
      'удалить', 'удалить пост', 'удалить твит',
      // Indonesian / Malay
      'hapus', 'hapus post', 'padam',
      // Polish
      'usuń', 'usuń post',
    ],
    undoRepost: [
      // English
      'undo repost', 'undo retweet',
      // Turkish
      'repostu geri al', 'yeniden göndermeyi geri al', "retweet'i geri al",
      // Spanish
      'deshacer repost', 'deshacer retweet',
      // Portuguese
      'desfazer repost', 'desfazer retweet',
      // French
      'annuler le repost', 'annuler le retweet',
      // German
      'repost rückgängig machen', 'retweet rückgängig machen',
      // Italian
      'annulla repost', 'annulla retweet',
      // Japanese
      'リポストを取り消す', 'リツイートを取り消す',
      // Korean
      '재게시 취소', '리트윗 취소',
    ],
    pinned: [
      'pinned', 'sabitlenmiş', 'sabitlendi', 'fijado', 'fixado',
      'épinglé', 'angeheftet', 'fissato', 'vastgezet',
      '固定', '고정', 'مثبت', 'закреплено', 'disematkan', 'przypięto',
    ],
    repost: [
      'reposted', 'retweeted', 'yeniden gönderdi', 'repostladı',
      'reposteó', 'retuiteó', 'repostou', 'retweetou',
      'a reposté', 'a retweeté', 'hat repostet', 'hat retweetet',
      'ha ripubblicato', 'heeft gerepost',
      'がリポスト', 'がリツイート', '님이 재게시', '님이 리트윗',
      'أعاد النشر', 'ретвитнул', 'сделал репост',
    ],
  };

  const stats = {
    deleted: 0,
    unretweeted: 0,
    skipped: 0,
    failed: 0,
    startTime: Date.now(),
  };

  const processedIds = new Set();
  let consecutiveFails = 0;

  // ---------- helpers ----------
  const randomDelay = (min = config.minDelay, max = config.maxDelay) => {
    const ms = min + Math.random() * (max - min);
    return new Promise(resolve => setTimeout(resolve, ms));
  };

  const waitFor = async (fn, timeout = 5000, interval = 200) => {
    const start = Date.now();
    while (Date.now() - start < timeout) {
      const result = fn();
      if (result) return result;
      await new Promise(r => setTimeout(r, interval));
    }
    return null;
  };

  const getTweetId = (tweetEl) => {
    const link = tweetEl?.querySelector('a[href*="/status/"]');
    const match = link?.href.match(/status\/(\d+)/);
    return match?.[1] || null;
  };

  const normalizeText = (str) => (str || '').replace(/\s+/g, ' ').trim().toLowerCase();

  const matchesAny = (text, keywords) => {
    const normalized = normalizeText(text);
    return keywords.some(kw => normalized === kw.toLowerCase() ||
                               normalized.startsWith(kw.toLowerCase() + ' ') ||
                               normalized.includes(kw.toLowerCase()));
  };

  const isPinned = (tweetEl) => {
    const ctx = tweetEl?.querySelector(selectors.socialContext);
    if (!ctx) return false;
    return matchesAny(ctx.textContent, i18n.pinned);
  };

  const isRetweet = (tweetEl) => {
    const ctx = tweetEl?.querySelector(selectors.socialContext);
    if (!ctx) return false;
    return matchesAny(ctx.textContent, i18n.repost);
  };

  const findMenuAction = () => {
    // 1) Most reliable: data-testid
    const byTestId = document.querySelector(selectors.deleteMenuItem);
    if (byTestId) return { el: byTestId, type: 'delete' };

    const items = Array.from(document.querySelectorAll(selectors.menuItem));
    if (items.length === 0) return null;

    // 2) Text-based delete match (multi-language)
    const deleteItem = items.find(item => matchesAny(item.textContent, i18n.delete));
    if (deleteItem) return { el: deleteItem, type: 'delete' };

    // 3) Undo repost fallback (for reposts where socialContext wasn't detected)
    const undoItem = items.find(item => matchesAny(item.textContent, i18n.undoRepost));
    if (undoItem) return { el: undoItem, type: 'unretweet-menu' };

    // 4) Debug
    console.warn('🔍 No delete option found. Menu items:',
      items.map(i => normalizeText(i.textContent)));
    return null;
  };

  const closeAnyOpenMenu = async () => {
    document.dispatchEvent(new KeyboardEvent('keydown', { key: 'Escape', bubbles: true }));
    await randomDelay(200, 400);
    document.body.click();
    await randomDelay(200, 400);
  };

  const getTweets = () => {
    return Array.from(document.querySelectorAll(selectors.tweet))
      .filter(tweet => {
        const id = getTweetId(tweet);
        if (!id) return false;
        if (processedIds.has(id)) return false;
        if (config.skipPinned && isPinned(tweet)) {
          processedIds.add(id);
          stats.skipped++;
          console.log(`📌 Skipped pinned: ${id}`);
          return false;
        }
        return true;
      });
  };

  const scrollToEnd = () => {
    window.scrollTo({ top: document.body.scrollHeight, behavior: 'auto' });
  };

  document.addEventListener('visibilitychange', () => {
    if (document.hidden) {
      console.warn('⚠️ Tab is in background! Keep it visible — otherwise the browser throttles setTimeout.');
    }
  });

  // ---------- core delete logic ----------
  const deleteTweet = async (tweet) => {
    const id = getTweetId(tweet);
    if (!id) return 'no-id';

    processedIds.add(id);

    const retweet = isRetweet(tweet);

    if (config.dryRun) {
      console.log(`🔍 [dry-run] ${retweet ? 'unretweet' : 'delete'}: ${id}`);
      return 'dry-run';
    }

    try {
      // Retweet path: use the unretweet button directly
      if (retweet) {
        const unretweetBtn = tweet.querySelector(selectors.unretweet);
        if (!unretweetBtn) return 'no-unretweet-btn';

        unretweetBtn.click();
        const confirm = await waitFor(
          () => document.querySelector(selectors.unretweetConfirm),
          3000
        );
        if (!confirm) return 'no-confirm';

        confirm.click();
        await randomDelay(config.betweenActions, config.betweenActions + 1500);
        stats.unretweeted++;
        console.log(`🔁 Unretweeted: ${id}`);
        return 'ok';
      }

      // Normal tweet path: caret → menu → confirm
      const caret = tweet.querySelector(selectors.caret);
      if (!caret) return 'no-caret';

      // Ensure the tweet is visible (virtualized list safety)
      tweet.scrollIntoView({ block: 'center', behavior: 'auto' });
      await randomDelay(300, 500);

      caret.click();
      await randomDelay(500, 800);

      const menuResult = await waitFor(() => findMenuAction(), 3000);
      if (!menuResult) {
        await closeAnyOpenMenu();
        return 'no-delete-option';
      }

      menuResult.el.click();
      await randomDelay(500, 800);

      const confirmSelector = menuResult.type === 'unretweet-menu'
        ? selectors.unretweetConfirm
        : selectors.deleteConfirm;

      const confirm = await waitFor(
        () => document.querySelector(confirmSelector),
        3000
      );
      if (!confirm) return 'no-confirm';

      confirm.click();
      await randomDelay(config.betweenActions, config.betweenActions + 1500);

      if (menuResult.type === 'unretweet-menu') {
        stats.unretweeted++;
        console.log(`🔁 Unretweeted (via menu): ${id}`);
      } else {
        stats.deleted++;
        console.log(`🗑️  Deleted: ${id}`);
      }
      return 'ok';
    } catch (err) {
      console.error(`❌ Error (${id}):`, err.message);
      await closeAnyOpenMenu();
      return 'error';
    }
  };

  const printStats = () => {
    const elapsed = Math.round((Date.now() - stats.startTime) / 1000);
    console.log(
      `📊 Deleted: ${stats.deleted} | Unretweeted: ${stats.unretweeted} | ` +
      `Skipped: ${stats.skipped} | Failed: ${stats.failed} | Elapsed: ${elapsed}s`
    );
  };

  // ---------- main loop ----------
  console.log(`🚀 Started ${config.dryRun ? '(DRY RUN)' : ''}`);
  console.log('⚠️  To stop: window.__stopDelete = true');
  window.__stopDelete = false;

  let emptyRounds = 0;
  const MAX_EMPTY_ROUNDS = 5;

  while (!window.__stopDelete) {
    const tweets = getTweets();

    if (tweets.length === 0) {
      emptyRounds++;
      console.log(`🔍 No tweets (${emptyRounds}/${MAX_EMPTY_ROUNDS}), scrolling...`);
      scrollToEnd();
      await randomDelay(config.scrollWait, config.scrollWait + 1000);

      if (emptyRounds >= MAX_EMPTY_ROUNDS) {
        console.log('✅ No more tweets. Finishing.');
        break;
      }
      continue;
    }

    emptyRounds = 0;

    // Process one tweet per round — the DOM rerenders after each deletion,
    // so re-querying each iteration is safer than batching.
    const tweet = tweets[0];

    let result = null;
    for (let attempt = 0; attempt < config.maxRetries; attempt++) {
      if (window.__stopDelete) break;
      result = await deleteTweet(tweet);
      if (result === 'ok' || result === 'dry-run') break;
      if (result === 'no-id' || result === 'no-caret') break;
      console.warn(`⚠️  Retry ${attempt + 1}/${config.maxRetries}: ${result}`);
      await closeAnyOpenMenu();
      await randomDelay(2000, 3000);
    }

    if (result === 'ok' || result === 'dry-run') {
      consecutiveFails = 0;
    } else {
      stats.failed++;
      consecutiveFails++;
      if (consecutiveFails >= config.maxConsecutiveFails) {
        console.error(`🛑 ${config.maxConsecutiveFails} consecutive failures. Possible rate limit — stopping.`);
        printStats();
        return stats;
      }
    }

    if ((stats.deleted + stats.unretweeted) > 0 &&
        (stats.deleted + stats.unretweeted) % 10 === 0) {
      printStats();
    }

    await randomDelay(config.minDelay, config.maxDelay);
  }

  console.log('🏁 Finished');
  printStats();
  return stats;
};

// Run it
deleteAllTweets().catch(err => console.error('Script crashed:', err));
```

---

## How It Works

1. **Finds tweets** on the current page using `data-testid="tweet"`.
2. **Extracts the tweet ID** from the permalink inside each tweet to deduplicate properly — X uses a virtualized list, so DOM nodes get recycled. ID-based tracking is the only reliable approach.
3. **Detects type**: normal tweet vs. repost vs. pinned. Reposts go through the unretweet button; normal tweets go through the overflow menu.
4. **Clicks through the UI**: caret (⋯) → "Delete" menu item → confirmation dialog. For reposts: retweet button → confirmation.
5. **Waits adaptively** using a `waitFor` helper that polls for elements, instead of relying on fixed sleeps.
6. **Scrolls** when the current viewport runs out of tweets, waits for X to load more, and continues.
7. **Stops** when no new tweets load after 5 consecutive scroll attempts.

---

## Known Limitations

- **~3,200 tweet limit**: X's web interface only exposes your most recent ~3,200 tweets via scrolling. This is an X-side limitation, not a script issue. To delete older tweets, you need the Twitter archive + API approach (see alternatives below).
- **Rate limits**: If X detects abnormal activity, your account may get a temporary action cooldown. The script's random delays and `maxConsecutiveFails` safeguard help, but aren't bulletproof. If you have thousands of tweets, split the work across multiple sessions.
- **Tab must stay visible**: Browsers throttle `setTimeout` in background tabs. Keep the X tab in the foreground (use a second monitor or split window).
- **Pinned tweets are skipped by default**: Unpin them manually first if you want them deleted, or set `skipPinned: false`.
- **Language coverage**: The script supports ~15 languages out of the box. If yours is missing, add it to the `i18n` object or open a PR.

---

## Troubleshooting

### "No delete option found. Menu items: [...]"

The script couldn't recognize the "Delete" label in your language. Check the logged menu items in the console and add the correct term to `i18n.delete`. Example:

```javascript
delete: [
  'delete', 'sil', 'your-language-word-here',
  // ...
],
```

### Script stops with "consecutive failures"

You've hit a soft rate limit. Wait 15–30 minutes, then restart with longer delays:

```javascript
deleteAllTweets({ minDelay: 5000, maxDelay: 8000, betweenActions: 12000 });
```

### Script runs but nothing happens

- Make sure you're on your **profile page** (`x.com/your_username`), not the home timeline.
- Make sure you're on the **Posts** tab, not Replies/Media/Likes.
- Scroll to the top of the page before running.

### Tab got throttled / script froze

Browsers aggressively throttle background tabs. Keep the X tab visible and active. On Chrome, you can disable this via `chrome://flags` → search "Throttle" → disable "Throttle JavaScript timers in background" (not recommended permanently).

---

## Alternatives

If this script doesn't fit your needs, consider:

- **[Cyd](https://cyd.social)** — open-source desktop app that automates deletion locally. Best for large accounts.
- **[Redact.dev](https://redact.dev)** — paid, supports date ranges and keyword filters. Handles rate limits gracefully.
- **[TweetDelete.net](https://tweetdelete.net)** — free, simple, but limited to the last 3,200 tweets (API constraint).
- **Twitter Archive + API**: Download your archive (`Settings → Your account → Download an archive`), parse `tweets.js` for IDs, and delete via the Twitter API. Only way to get past the 3,200 limit.

---

## Disclaimer

This script interacts with X's web interface through the DOM. It may break if X changes its markup — selectors like `data-testid="tweet"` have been stable for years, but there are no guarantees. Use at your own risk. The author is not responsible for lost tweets, rate-limited accounts, or any other consequences.

**Always download your archive before running this script.**

---

## Contributing

PRs welcome — especially for:

- Additional language translations in the `i18n` object
- Selector updates if X changes its markup
- New features (date range filtering, keyword filtering, etc.)

---

## License

MIT — do whatever you want with it.
