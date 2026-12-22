<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Privacy Policy - TKU Media Player</title>
  <style>
    :root {
      --bg: #0b0d0e;
      --card-bg: #14171a;
      --text: #e6eaee;
      --muted: #9aa4ad;
      --accent: #d2f277;
      --border: #252b30;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
      background-color: var(--bg);
      color: var(--text);
      line-height: 1.7;
      padding: 32px 16px;
    }

    .container {
      max-width: 800px;
      margin: 0 auto;
      background-color: var(--card-bg);
      border: 1px solid var(--border);
      border-radius: 16px;
      padding: 40px 32px;
      box-shadow: 0 12px 32px rgba(0, 0, 0, 0.45);
    }

    header {
      border-bottom: 1px solid var(--border);
      padding-bottom: 24px;
      margin-bottom: 28px;
    }

    .badge {
      display: inline-block;
      font-size: 0.78rem;
      font-weight: 600;
      letter-spacing: 0.04em;
      text-transform: uppercase;
      color: #0b0d0e;
      background-color: var(--accent);
      padding: 4px 10px;
      border-radius: 999px;
      margin-bottom: 12px;
    }

    h1 {
      font-size: 2rem;
      line-height: 1.25;
      color: #ffffff;
      margin-bottom: 8px;
    }

    .updated {
      color: var(--muted);
      font-size: 0.92rem;
    }

    h2 {
      font-size: 1.2rem;
      color: var(--accent);
      margin-top: 28px;
      margin-bottom: 10px;
    }

    p {
      color: var(--text);
      margin-bottom: 14px;
      font-size: 0.98rem;
    }

    ul {
      margin: 8px 0 16px 22px;
      color: var(--text);
      font-size: 0.96rem;
    }

    li {
      margin-bottom: 6px;
    }

    a {
      color: var(--accent);
      text-decoration: none;
      border-bottom: 1px solid rgba(210, 242, 119, 0.4);
    }

    a:hover {
      border-bottom-color: var(--accent);
    }

    footer {
      margin-top: 36px;
      padding-top: 20px;
      border-top: 1px solid var(--border);
      font-size: 0.88rem;
      color: var(--muted);
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      gap: 10px;
    }

    @media (max-width: 600px) {
      .container {
        padding: 28px 20px;
      }

      h1 {
        font-size: 1.6rem;
      }
    }
  </style>
</head>
<body>
  <main class="container">
    <header>
      <span class="badge">TKU Media Player</span>
      <h1>Privacy Policy</h1>
      <p class="updated">Effective Date: December 22, 2026</p>
    </header>

    <section>
      <p>
        TKU Media Player (&ldquo;the App&rdquo;) is built with respect for your privacy.
        This Privacy Policy explains how the App handles your files, settings, and optional online features.
      </p>

      <h2>1. Data Collection</h2>
      <p>
        TKU Media Player does <strong>not</strong> collect, store, transmit, track, or sell any personal
        information, usage analytics, or telemetry data to external servers.
      </p>

      <h2>2. Local File Access</h2>
      <p>
        The App requests access to files on your device solely to perform the media tasks you choose, including:
      </p>
      <ul>
        <li>4K video and multi-audio track playback</li>
        <li>Video trimming, merging, compression, and MP3 extraction</li>
        <li>Voice enhancement, karaoke export, and subtitle management</li>
      </ul>
      <p>
        All media processing happens locally on your Windows device. Your videos, audio files, and subtitles
        are never uploaded by the App to any server owned by the developer.
      </p>

      <h2>3. Optional Third-Party Services &amp; API Keys</h2>
      <p>
        If you voluntarily use optional features such as automated subtitle transcription or generation
        by providing your own API key (for example, the Google Gemini API), the relevant audio or text data
        is sent directly from your device to that third-party service under their own privacy policy.
        TKU Media Player does not store, intercept, or access your API keys on any external server.
      </p>

      <h2>4. Network Access</h2>
      <p>
        The App uses an internet connection only when you trigger optional online features or check for
        software updates.
      </p>

      <h2>5. Crash Recovery &amp; Local Preferences</h2>
      <p>
        Features such as Global Crash Guard, auto-recovery, playlists, and player preferences are saved
        locally on your computer to improve reliability and user experience.
      </p>

      <h2>6. Children&rsquo;s Privacy</h2>
      <p>
        Because the App does not collect personal data from users of any age, it does not knowingly collect
        personal information from children.
      </p>

      <h2>7. Changes to This Policy</h2>
      <p>
        This Privacy Policy may be updated as new features are added to TKU Media Player.
        Any updates will be posted on this page with an updated effective date.
      </p>

      <h2>8. Contact</h2>
      <p>
        If you have questions about this Privacy Policy or the App, you can reach us through the official
        GitHub repository:
        <a href="https://github.com/tkuplayer/TKU-Media-Player" target="_blank" rel="noopener noreferrer">
          github.com/tkuplayer/TKU-Media-Player
        </a>
      </p>
    </section>

    <footer>
      <span>&copy; 2026 TKU Media Player</span>
      <a href="https://tkuplayer.github.io/TKU-Media-Player/">Back to Home</a>
    </footer>
  </main>
</body>
</html>
