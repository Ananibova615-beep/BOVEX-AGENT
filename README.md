# BOVEX Android app

Native Android wrapper (Capacitor) around your BOVEX mobile page. Native voice dictation included.

## Get the APK (no Android Studio needed)
1. Create a free GitHub account and a NEW PRIVATE repository.
2. Upload everything in this folder to it (keep the .github folder).
3. Repo > Settings > Secrets and variables > Actions > Variables > New repository variable:
   Name: BOVEX_URL
   Value: the full address of your page, e.g. https://your-pc.your-tailnet.ts.net/mobile.html
   (http://100.x.x.x:PORT/mobile.html also works.)
4. Actions tab > "Build APK" > Run workflow. Wait ~5-8 minutes.
5. Open the finished run > Artifacts > BOVEX-apk > download, unzip, send app-debug.apk to your phone.
6. On the phone, open the .apk and allow "Install unknown apps" when asked.

## Notes
- Your PC must be on and reachable (Tailscale connected) for BOVEX to answer.
- The server must serve mobile.html and /api/* at that address.
- Debug-signed APK: fine for personal use, not for the Play Store.
- To change the server address later, edit the BOVEX_URL variable and re-run the workflow.
