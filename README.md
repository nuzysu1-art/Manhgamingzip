<!DOCTYPE html>
<html lang="vi">
  <head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no, viewport-fit=cover">
    <meta name="apple-mobile-web-app-capable" content="yes">
    <meta name="mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
    <meta name="apple-mobile-web-app-title" content="Media">
    <meta name="theme-color" content="#0a0a0c">
    <link id="pwaManifest" rel="manifest" href="">
    <link id="appleTouchIcon" rel="apple-touch-icon" href="">
    <title>Music & Video Player</title>
    <style>
      *{box-sizing:border-box;margin:0;padding:0;-webkit-tap-highlight-color:transparent}
      :root{
        --bg:#09090b;
        --glass:rgba(255,255,255,.02);
        --glass-hover:rgba(255,255,255,.08);
        --border:rgba(255,255,255,.22);
        --border-top:rgba(255,255,255,.45);
        --txt:#ffffff;
        --dim:rgba(255,255,255,.85);
        --r:24px;
        --ease:cubic-bezier(.22,1,.36,1)
      }
      html,body{height:100%;min-height:100%;background:var(--bg);color:var(--txt);font-family:-apple-system,BlinkMacSystemFont,"SF Pro Display","Inter","Segoe UI",sans-serif;overscroll-behavior-y:none}
      body{min-height:100dvh;overflow-x:hidden;padding-bottom:calc(env(safe-area-inset-bottom) + 72px);-webkit-font-smoothing:antialiased;user-select:none;text-shadow:0 1px 8px rgba(0,0,0,.7),0 0 2px rgba(0,0,0,.9)}

      .bg-viewport{
        position:fixed;
        inset:0;
        z-index:0;
        pointer-events:none;
        background:#09090b;
        overflow:hidden
      }
      .bg-stage{
        position:absolute;
        inset:0;
        width:100%;
        height:100%;
        border-radius:34px;
        overflow:hidden;
        background:#09090b
      }
      .bg-img,.bg-video,.bg-overlay{
        position:absolute;
        inset:0;
        width:100%;
        height:100%;
        pointer-events:none;
        border-radius:inherit
      }
      .bg-img{
        z-index:0;
        object-fit:cover;
        object-position:center;
        display:block;
        background:#09090b
      }
      .bg-img[hidden]{display:none}
      .bg-video{
        z-index:0;
        object-fit:cover;
        object-position:center;
        display:block;
        background:#09090b
      }
      .bg-video[hidden]{display:none}
      .bg-overlay{
        z-index:1;
        border-radius:inherit;
        box-shadow:inset 0 0 0 1px rgba(255,255,255,.16);
        background:linear-gradient(180deg,rgba(9,9,11,.06),rgba(9,9,11,.02) 50%,rgba(9,9,11,.18))
      }

      .app{position:relative;z-index:2;width:min(100%,480px);margin:auto;padding:calc(env(safe-area-inset-top) + 6px) 12px 22px}

      .page{display:none;animation:pageIn .24s var(--ease)}
      .page.active{display:block}
      @keyframes pageIn{from{opacity:0;transform:translateY(6px)}to{opacity:1;transform:none}}

      .card,.track,.count,.ico-wrap{
        background:var(--glass);
        border:1px solid var(--border);
        border-top-color:var(--border-top);
        backdrop-filter:none;
        -webkit-backdrop-filter:none;
        box-shadow:0 14px 32px rgba(0,0,0,.2),inset 0 1px 0 rgba(255,255,255,.24)
      }

      .card{border-radius:var(--r);padding:18px;margin-bottom:18px}

      .pwa-sync-banner{
        display:flex;
        align-items:center;
        justify-content:space-between;
        gap:10px;
        padding:12px 14px;
        margin-bottom:14px;
        border-radius:20px;
        background:rgba(255,255,255,.12);
        border:1px solid rgba(255,255,255,.42);
        backdrop-filter:blur(12px);
        -webkit-backdrop-filter:blur(12px);
        box-shadow:0 10px 26px rgba(0,0,0,.32)
      }
      .pwa-sync-banner[hidden]{display:none}
      .pwa-sync-text{flex:1;min-width:0;font-size:11.5px;line-height:1.45;color:#fff}
      .pwa-sync-text b{display:block;font-size:12.5px;margin-bottom:2px}
      .pwa-sync-actions{display:flex;align-items:center;gap:6px;flex-shrink:0}
      .pwa-sync-btn{
        padding:8px 12px;
        border-radius:12px;
        border:0;
        background:#ffffff;
        color:#09090b;
        font-size:11.5px;
        font-weight:750;
        text-shadow:none
      }
      .pwa-sync-close{
        width:28px;
        height:28px;
        border-radius:50%;
        border:1px solid rgba(255,255,255,.3);
        background:rgba(0,0,0,.3);
        color:#fff;
        font-size:14px;
        display:grid;
        place-items:center
      }

      @property --beam-angle{
        syntax:'<angle>';
        inherits:false;
        initial-value:0deg
      }

      @property --beam-hue{
        syntax:'<angle>';
        inherits:false;
        initial-value:0deg
      }

      @keyframes beamOrbit{
        to{--beam-angle:360deg}
      }

      @keyframes beamHueFlow{
        to{--beam-hue:360deg}
      }

      #nowCard{
        position:relative;
        isolation:isolate;
        transition:border-color .45s var(--ease),box-shadow .45s var(--ease)
      }

      #nowCard.playing{
        border-color:rgba(255,255,255,.16);
        border-top-color:rgba(255,255,255,.28);
        box-shadow:0 18px 42px rgba(0,0,0,.38),inset 0 1px 0 rgba(255,255,255,.16)
      }

      #nowCard::before{
        content:"";
        position:absolute;
        inset:-2px;
        border-radius:calc(var(--r) + 2px);
        padding:2.5px;
        background:conic-gradient(
          from var(--beam-angle),
          transparent 0deg,
          transparent 268deg,
          hsl(calc(190deg + var(--beam-hue)) 95% 62% / .16) 295deg,
          hsl(calc(285deg + var(--beam-hue)) 95% 68% / .65) 326deg,
          hsl(calc(340deg + var(--beam-hue)) 100% 74% / .95) 346deg,
          #ffffff 355deg,
          hsl(calc(45deg + var(--beam-hue)) 100% 75% / .8) 358.5deg,
          transparent 360deg
        );
        -webkit-mask:linear-gradient(#000 0 0) content-box,linear-gradient(#000 0 0);
        -webkit-mask-composite:xor;
        mask:linear-gradient(#000 0 0) content-box,linear-gradient(#000 0 0);
        mask-composite:exclude;
        filter:blur(7px);
        opacity:0;
        pointer-events:none;
        z-index:2;
        transition:opacity .55s var(--ease)
      }

      #nowCard::after{
        content:"";
        position:absolute;
        inset:-1px;
        border-radius:var(--r);
        padding:1.75px;
        background:conic-gradient(
          from var(--beam-angle),
          transparent 0deg,
          transparent 276deg,
          hsl(calc(190deg + var(--beam-hue)) 100% 65% / .18) 300deg,
          hsl(calc(280deg + var(--beam-hue)) 100% 70% / .75) 328deg,
          hsl(calc(335deg + var(--beam-hue)) 100% 78% / 1) 347deg,
          #ffffff 355.5deg,
          hsl(calc(50deg + var(--beam-hue)) 100% 80% / .85) 359deg,
          transparent 360deg
        );
        -webkit-mask:linear-gradient(#000 0 0) content-box,linear-gradient(#000 0 0);
        -webkit-mask-composite:xor;
        mask:linear-gradient(#000 0 0) content-box,linear-gradient(#000 0 0);
        mask-composite:exclude;
        opacity:0;
        pointer-events:none;
        z-index:3;
        transition:opacity .45s var(--ease)
      }

      #nowCard.playing::before,
      #nowCard.playing::after{
        opacity:1;
        animation:
        beamOrbit 3.4s linear infinite,
        beamHueFlow 7s linear infinite
      }

      .now-top{display:flex;align-items:center;gap:14px;margin-bottom:18px}
      .wave-box{
        width:64px;
        height:64px;
        flex-shrink:0;
        border-radius:18px;
        background:rgba(255,255,255,.03);
        border:1px solid rgba(255,255,255,.26);
        position:relative;
        overflow:hidden;
        display:grid;
        place-items:center;
        transition:border-color .35s var(--ease),box-shadow .35s var(--ease)
      }
      .wave-box.active{
        border-color:rgba(255,255,255,.5);
        box-shadow:0 0 18px rgba(255,255,255,.14),inset 0 0 12px rgba(255,255,255,.08)
      }
      .wave-box svg{width:24px;height:24px;stroke:rgba(255,255,255,.9);fill:none;stroke-width:1.8;transition:opacity .25s;filter:drop-shadow(0 1px 4px rgba(0,0,0,.6))}
      .wave-box.active svg{opacity:0}

      .eq-bars{
        position:absolute;
        inset:0;
        display:flex;
        align-items:center;
        justify-content:center;
        gap:4px;
        opacity:0;
        transition:opacity .25s
      }
      .wave-box.active .eq-bars{opacity:1}
      .eq-bars i{
        display:block;
        width:3px;
        height:8px;
        border-radius:99px;
        background:#ffffff;
        box-shadow:0 0 8px rgba(255,255,255,.55);
        animation:eqPulse 1s ease-in-out infinite alternate
      }
      .eq-bars i:nth-child(1){animation-duration:.75s;animation-delay:.1s}
      .eq-bars i:nth-child(2){animation-duration:.55s;animation-delay:.3s}
      .eq-bars i:nth-child(3){animation-duration:.85s;animation-delay:.0s}
      .eq-bars i:nth-child(4){animation-duration:.6s;animation-delay:.25s}
      .eq-bars i:nth-child(5){animation-duration:.7s;animation-delay:.15s}
      @keyframes eqPulse{
        0%{height:6px;opacity:.7}
        100%{height:28px;opacity:1}
      }

      .track-info{flex:1;min-width:0}
      .track-title{font-size:17px;font-weight:700;letter-spacing:-.2px;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
      .track-artist{font-size:12.5px;color:var(--dim);margin-top:4px;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
      .track-artist:empty{display:none}

      .badge-row{display:flex;align-items:center;flex-wrap:wrap;gap:6px;margin-top:7px}
      .id-pill{
        display:inline-flex;
        align-items:center;
        gap:5px;
        padding:4px 10px;
        border-radius:99px;
        border:1px solid rgba(255,255,255,.32);
        background:rgba(255,255,255,.05);
        color:#fff;
        font-size:10.5px;
        font-weight:650;
        transition:all .2s var(--ease)
      }
      .id-pill:active{transform:scale(.94);background:rgba(255,255,255,.2)}
      .id-pill svg{width:12px;height:12px;stroke:currentColor;fill:none;stroke-width:2.2}
      .id-pill.scanning{background:#ffffff;color:#09090b;text-shadow:none;animation:pulseBadge 1.1s infinite alternate}
      .mix-pill{
        display:inline-flex;
        align-items:center;
        gap:5px;
        padding:4px 10px;
        border-radius:99px;
        border:1px solid rgba(52,211,153,.55);
        background:rgba(52,211,153,.14);
        color:#ffffff;
        font-size:10.5px;
        font-weight:650;
        transition:all .2s var(--ease)
      }
      .mix-pill:active{transform:scale(.94)}
      .mix-pill.exclusive{
        border-color:rgba(255,255,255,.32);
        background:rgba(255,255,255,.05)
      }
      @keyframes pulseBadge{from{opacity:.7}to{opacity:1}}

      .progress{margin-bottom:18px}
      .seek{
        height:5px;
        width:100%;
        border-radius:99px;
        background:rgba(255,255,255,.26);
        overflow:hidden;
        cursor:pointer;
        margin-bottom:7px;
        box-shadow:0 1px 4px rgba(0,0,0,.4)
      }
      .seek-fill{
        height:100%;
        width:0;
        border-radius:99px;
        background:#ffffff;
        box-shadow:0 0 10px rgba(255,255,255,.8)
      }
      .time-row{display:flex;justify-content:space-between;font-size:10.5px;color:var(--dim);font-weight:600;font-variant-numeric:tabular-nums}

      .controls{display:flex;justify-content:space-between;align-items:center;padding:0 6px}
      .ctrl{
        width:42px;
        height:42px;
        border-radius:50%;
        border:0;
        background:transparent;
        display:grid;
        place-items:center;
        color:rgba(255,255,255,.92);
        transition:transform .18s var(--ease),background .18s,color .18s
      }
      .ctrl:active{transform:scale(.88);background:rgba(255,255,255,.12)}
      .ctrl svg{width:20px;height:20px;stroke:currentColor;fill:none;stroke-width:2;stroke-linecap:round;stroke-linejoin:round;filter:drop-shadow(0 1px 5px rgba(0,0,0,.65))}
      .ctrl.active{color:#ffffff;background:rgba(255,255,255,.14);border:1px solid rgba(255,255,255,.3)}

      .ctrl.play{
        width:58px;
        height:58px;
        background:rgba(255,255,255,.04);
        border:1.5px solid rgba(255,255,255,.45);
        border-top-color:rgba(255,255,255,.72);
        color:#ffffff;
        box-shadow:0 8px 24px rgba(0,0,0,.22),inset 0 1px 0 rgba(255,255,255,.3)
      }
      .ctrl.play:active{transform:scale(.92);background:rgba(255,255,255,.16)}
      .ctrl.play svg{width:22px;height:22px;fill:#ffffff;stroke:#ffffff;filter:drop-shadow(0 2px 6px rgba(0,0,0,.7))}

      .extras{
        display:grid;
        grid-template-columns:repeat(3,1fr);
        gap:8px;
        margin-top:18px;
        padding-top:14px;
        border-top:1px solid rgba(255,255,255,.18)
      }
      .extra{
        border:1px solid rgba(255,255,255,.18);
        background:rgba(255,255,255,.02);
        border-radius:14px;
        display:flex;
        flex-direction:column;
        align-items:center;
        gap:5px;
        padding:9px 4px;
        color:var(--dim);
        transition:all .18s var(--ease)
      }
      .extra svg{width:17px;height:17px;stroke:currentColor;fill:none;stroke-width:1.9;stroke-linecap:round;stroke-linejoin:round;filter:drop-shadow(0 1px 4px rgba(0,0,0,.6))}
      .extra span{font-size:9px;font-weight:650;letter-spacing:.3px}
      .extra:active{transform:scale(.94);background:rgba(255,255,255,.14);color:#fff}

      .sec-title{display:flex;justify-content:space-between;align-items:center;margin:0 4px 10px}
      .sec-title h3{font-size:14px;font-weight:700;letter-spacing:-.1px}
      .count{padding:4px 10px;border-radius:99px;font-size:10.5px;font-weight:600;color:var(--dim)}

      .playlist{display:flex;flex-direction:column;gap:8px}
      .track{
        --audio-pulse:0;
        position:relative;
        display:flex;
        align-items:center;
        gap:12px;
        padding:10px 12px;
        border-radius:18px;
        cursor:pointer;
        min-width:0;
        transition:transform .18s var(--ease),border-color .28s var(--ease),box-shadow .28s var(--ease);
        will-change:box-shadow,border-color
      }
      .track:active{transform:scale(.982)}

      .track.playing{
        background:var(--glass);
        backdrop-filter:none;
        -webkit-backdrop-filter:none;
        border:1.5px solid rgba(255,255,255,calc(.62 + var(--audio-pulse) * .38));
        border-top-color:rgba(255,255,255,calc(.88 + var(--audio-pulse) * .12));
        box-shadow:
        0 12px 30px rgba(0,0,0,.26),
        0 0 calc(10px + var(--audio-pulse) * 18px) rgba(255,255,255,calc(.2 + var(--audio-pulse) * .42)),
        0 0 calc(2px + var(--audio-pulse) * 3px) rgba(255,255,255,calc(.45 + var(--audio-pulse) * .55)),
        inset 0 1px 0 rgba(255,255,255,calc(.55 + var(--audio-pulse) * .45)),
        inset 0 -1px 0 rgba(255,255,255,calc(.18 + var(--audio-pulse) * .28))
      }

      .track.playing.is-live{
        transition:transform .18s var(--ease)
      }

      .t-ico{
        width:40px;
        height:40px;
        flex-shrink:0;
        border-radius:12px;
        display:grid;
        place-items:center;
        background:rgba(255,255,255,.04);
        border:1px solid rgba(255,255,255,.22);
        color:#fff;
        transition:background .25s var(--ease),color .25s var(--ease),box-shadow .25s var(--ease)
      }
      .track.playing .t-ico{
        background:rgba(255,255,255,.96);
        color:#09090b;
        border-color:#ffffff;
        box-shadow:0 4px 14px rgba(255,255,255,.32)
      }
      .track.playing.is-live .t-ico{
        transition:none;
        box-shadow:0 0 calc(10px + var(--audio-pulse) * 14px) rgba(255,255,255,calc(.35 + var(--audio-pulse) * .5))
      }
      .t-ico svg{width:18px;stroke:currentColor;fill:none;stroke-width:2}
      .t-info{flex:1;min-width:0}
      .t-title{font-size:13px;font-weight:650;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
      .track.playing .t-title{font-weight:700;text-shadow:0 1px 10px rgba(0,0,0,.85)}
      .t-artist{font-size:11px;color:var(--dim);margin-top:2px;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
      .t-artist:empty{display:none}
      .t-dur{font-size:11px;color:var(--dim);flex-shrink:0;font-variant-numeric:tabular-nums}
      .t-act{
        width:28px;
        height:28px;
        border-radius:9px;
        background:transparent;
        border:0;
        color:var(--dim);
        font-size:16px;
        display:grid;
        place-items:center
      }
      .t-act:active{background:rgba(255,255,255,.14);color:#fff}

      .empty{text-align:center;padding:30px 16px}
      .ico-wrap{width:56px;height:56px;border-radius:18px;margin:0 auto 12px;display:grid;place-items:center}
      .ico-wrap svg{width:24px;stroke:#fff;fill:none;stroke-width:1.8;filter:drop-shadow(0 1px 4px rgba(0,0,0,.6))}
      .empty p{font-size:12.5px;line-height:1.65;color:var(--dim)}
      .empty b{color:#fff}

      /* PHÂN TRANG XEM VIDEO */
      .vid-stage{padding:10px;margin-bottom:14px}
      .vid-screen{
        width:100%;
        margin:0 auto;
        border-radius:16px;
        background:rgba(12,12,16,.48);
        border:1px solid rgba(255,255,255,.24);
        overflow:hidden;
        position:relative;
        display:flex;
        align-items:center;
        justify-content:center;
        max-height:46dvh
      }
      .vid-screen.empty-stage{
        width:100%;
        min-height:175px;
        aspect-ratio:16/9;
        background:rgba(255,255,255,.03)
      }
      .vid-screen.portrait-stage{
        width:100%;
        height:45dvh;
        max-height:45dvh
      }
      .vid-ambient-canvas{
        position:absolute;
        inset:-18px;
        width:calc(100% + 36px);
        height:calc(100% + 36px);
        object-fit:cover;
        filter:blur(24px) brightness(.72) saturate(1.18);
        transform:scale(1.06);
        pointer-events:none;
        z-index:0
      }
      .vid-ambient-canvas[hidden]{display:none}
      .vid-screen video{
        position:relative;
        z-index:1;
        display:block;
        width:100%;
        height:100%;
        max-height:46dvh;
        object-fit:contain;
        background:transparent;
        border-radius:inherit
      }
      .vid-screen.has-crop video{
        width:100%;
        height:100%;
        object-fit:cover;
        object-position:center
      }
      .vid-screen.portrait-stage video{
        width:auto;
        height:100%;
        max-width:100%;
        max-height:45dvh;
        object-fit:contain;
        border-radius:10px;
        box-shadow:0 8px 28px rgba(0,0,0,.55)
      }
      .vid-screen video[hidden]{display:none}
      .vid-placeholder{
        position:absolute;
        inset:0;
        z-index:2;
        display:flex;
        flex-direction:column;
        align-items:center;
        justify-content:center;
        gap:8px;
        padding:14px;
        text-align:center;
        color:var(--dim);
        font-size:11.5px
      }
      .vid-placeholder[hidden]{display:none}
      .vid-placeholder svg{width:28px;height:28px;stroke:#fff;fill:none;stroke-width:1.8;opacity:.85}
      .vid-now-bar{
        display:flex;
        align-items:center;
        justify-content:space-between;
        gap:10px;
        margin-top:9px;
        padding:0 2px
      }
      .vid-now-info{flex:1;min-width:0}
      .vid-now-title{font-size:14px;font-weight:700;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
      .vid-now-sub{font-size:11px;color:var(--dim);margin-top:2px}
      .btn-upload-vid{
        flex-shrink:0;
        border-radius:999px;
        padding:8px 13px;
        background:rgba(255,255,255,.04);
        color:#ffffff;
        border:1px solid rgba(255,255,255,.35);
        border-top-color:rgba(255,255,255,.58);
        font-size:11.5px;
        font-weight:700;
        text-shadow:0 1px 6px rgba(0,0,0,.75);
        display:inline-flex;
        align-items:center;
        gap:5px;
        box-shadow:0 6px 18px rgba(0,0,0,.22),inset 0 1px 0 rgba(255,255,255,.26);
        transition:transform .18s var(--ease),background .18s,border-color .18s
      }
      .btn-upload-vid:active{
        transform:scale(.95);
        background:rgba(255,255,255,.14);
        border-color:rgba(255,255,255,.65)
      }
      .btn-upload-vid svg{width:14px;height:14px;stroke:currentColor;fill:none;stroke-width:2.2;stroke-linecap:round;filter:drop-shadow(0 1px 4px rgba(0,0,0,.6))}

      .vid-album{
        display:grid;
        grid-template-columns:repeat(3,1fr);
        gap:6px
      }
      .vid-album[hidden]{display:none}
      .album-cell{
        position:relative;
        aspect-ratio:1/1;
        border-radius:13px;
        overflow:hidden;
        background:#121218;
        border:1px solid rgba(255,255,255,.22);
        cursor:pointer;
        transition:transform .16s var(--ease),border-color .16s,box-shadow .16s
      }
      .album-cell:active{transform:scale(.95)}
      .album-cell.playing{
        border:2px solid #ffffff;
        box-shadow:0 0 0 2px rgba(255,255,255,.25),0 8px 20px rgba(0,0,0,.45)
      }
      .album-cell img.album-poster{
        width:100%;
        height:100%;
        object-fit:cover;
        display:block;
        pointer-events:none
      }
      .album-fallback{
        width:100%;
        height:100%;
        display:grid;
        place-items:center;
        background:linear-gradient(135deg,rgba(255,255,255,.08),rgba(255,255,255,.02));
        color:rgba(255,255,255,.75)
      }
      .album-fallback svg{width:26px;height:26px;stroke:currentColor;fill:none;stroke-width:1.8}
      .album-shade{
        position:absolute;
        inset:0;
        background:linear-gradient(180deg,rgba(0,0,0,.42) 0%,transparent 36%,transparent 54%,rgba(0,0,0,.82) 100%);
        pointer-events:none
      }
      .album-tag{
        position:absolute;
        top:6px;
        left:6px;
        right:34px;
        font-size:10px;
        font-weight:700;
        color:#fff;
        white-space:nowrap;
        overflow:hidden;
        text-overflow:ellipsis;
        pointer-events:none
      }
      .album-more{
        position:absolute;
        top:5px;
        right:5px;
        z-index:2;
        width:26px;
        height:26px;
        border-radius:50%;
        border:1px solid rgba(255,255,255,.38);
        background:rgba(15,15,20,.65);
        backdrop-filter:blur(6px);
        -webkit-backdrop-filter:blur(6px);
        color:#fff;
        font-size:13px;
        font-weight:700;
        line-height:1;
        display:grid;
        place-items:center
      }
      .album-more:active{transform:scale(.88);background:rgba(255,255,255,.3)}
      .album-foot{
        position:absolute;
        left:6px;
        right:6px;
        bottom:5px;
        display:flex;
        align-items:center;
        justify-content:space-between;
        gap:4px;
        pointer-events:none
      }
      .album-play-dot{
        width:16px;
        height:16px;
        border-radius:50%;
        background:rgba(255,255,255,.22);
        display:grid;
        place-items:center;
        flex-shrink:0
      }
      .album-cell.playing .album-play-dot{background:#ffffff}
      .album-play-dot svg{width:8px;height:8px;fill:#fff;stroke:none;margin-left:1px}
      .album-cell.playing .album-play-dot svg{fill:#09090b}
      .album-dur{
        font-size:10px;
        font-weight:700;
        color:#fff;
        font-variant-numeric:tabular-nums;
        white-space:nowrap;
        overflow:hidden;
        text-overflow:ellipsis
      }

      .sheet-backdrop{
        position:fixed;
        inset:0;
        z-index:30;
        background:rgba(0,0,0,.55);
        backdrop-filter:blur(4px);
        -webkit-backdrop-filter:blur(4px);
        display:flex;
        align-items:flex-end;
        justify-content:center;
        padding:16px 16px calc(env(safe-area-inset-bottom) + 16px);
        animation:fadeIn .18s ease
      }
      .sheet-backdrop[hidden]{display:none}
      @keyframes fadeIn{from{opacity:0}to{opacity:1}}
      .action-sheet{
        width:min(100%,420px);
        border-radius:24px;
        background:rgba(26,26,32,.94);
        border:1px solid rgba(255,255,255,.28);
        border-top-color:rgba(255,255,255,.5);
        backdrop-filter:blur(18px);
        -webkit-backdrop-filter:blur(18px);
        padding:16px;
        box-shadow:0 20px 44px rgba(0,0,0,.6);
        animation:sheetUp .22s var(--ease)
      }
      @keyframes sheetUp{from{transform:translateY(20px);opacity:.5}to{transform:none;opacity:1}}
      .sheet-head{
        padding:4px 6px 14px;
        border-bottom:1px solid rgba(255,255,255,.14);
        margin-bottom:10px
      }
      .sheet-title{
        font-size:14px;
        font-weight:700;
        white-space:nowrap;
        overflow:hidden;
        text-overflow:ellipsis
      }
      .sheet-sub{
        font-size:11.5px;
        line-height:1.45;
        color:var(--dim);
        margin-top:4px
      }
      .sheet-btn{
        width:100%;
        display:flex;
        align-items:center;
        gap:12px;
        padding:13px 14px;
        border-radius:15px;
        border:1px solid rgba(255,255,255,.14);
        background:rgba(255,255,255,.06);
        color:#fff;
        font-size:13.5px;
        font-weight:650;
        margin-bottom:8px;
        text-align:left;
        transition:transform .15s var(--ease),background .15s
      }
      .sheet-btn:last-child{margin-bottom:0}
      .sheet-btn:active{transform:scale(.97);background:rgba(255,255,255,.14)}
      .sheet-btn.primary{
        background:#ffffff;
        color:#09090b;
        border-color:#ffffff;
        text-shadow:none
      }
      .sheet-btn svg{width:18px;height:18px;stroke:currentColor;fill:none;stroke-width:2;stroke-linecap:round;stroke-linejoin:round;flex-shrink:0}
      .sheet-btn.danger{
        color:#ff6b6b;
        background:rgba(248,113,113,.1);
        border-color:rgba(248,113,113,.28)
      }
      .sheet-btn.danger:active{background:rgba(248,113,113,.22)}
      .sheet-btn.cancel{
        justify-content:center;
        color:var(--dim);
        background:transparent;
        border-color:rgba(255,255,255,.14);
        margin-top:4px
      }

      .corner-dock{
        position:fixed !important;
        z-index:25;
        right:14px;
        bottom:max(12px,env(safe-area-inset-bottom));
        display:inline-flex;
        align-items:center;
        padding:3px;
        border-radius:999px;
        border:1px solid rgba(255,255,255,.36);
        border-top-color:rgba(255,255,255,.62);
        background:rgba(18,18,24,.76);
        backdrop-filter:blur(14px);
        -webkit-backdrop-filter:blur(14px);
        box-shadow:0 10px 24px rgba(0,0,0,.45),inset 0 1px 0 rgba(255,255,255,.22);
        transform:translateZ(0);
        -webkit-transform:translateZ(0);
        touch-action:manipulation
      }
      .dock-btn{
        display:inline-flex;
        align-items:center;
        gap:5px;
        height:30px;
        padding:0 10px;
        border:0;
        border-radius:999px;
        background:transparent;
        color:#ffffff;
        font-size:11px;
        font-weight:700;
        letter-spacing:-.1px;
        white-space:nowrap;
        transition:transform .16s var(--ease),background .16s,color .16s
      }
      .dock-btn:active{transform:scale(.92);background:rgba(255,255,255,.18)}
      .dock-btn svg{width:13px;height:13px;stroke:currentColor;fill:none;stroke-width:2.1;stroke-linecap:round;stroke-linejoin:round;flex-shrink:0}
      .dock-btn.clean-btn{color:rgba(255,255,255,.88)}
      .dock-btn.clean-btn.cleaning svg{animation:spinClean .7s linear infinite}
      @keyframes spinClean{to{transform:rotate(360deg)}}
      .dock-sep{
        width:1px;
        height:14px;
        background:rgba(255,255,255,.22);
        flex-shrink:0
      }
      .corner-badge{
        min-width:15px;
        height:15px;
        padding:0 4px;
        border-radius:99px;
        background:#ffffff;
        color:#09090b;
        font-size:9.5px;
        font-weight:800;
        display:grid;
        place-items:center;
        text-shadow:none
      }
      .corner-badge:empty{display:none}

      .toast-wrap{position:fixed;z-index:40;top:calc(env(safe-area-inset-top) + 14px);left:50%;transform:translateX(-50%);width:calc(100% - 36px);max-width:380px;display:flex;flex-direction:column;gap:8px;pointer-events:none}
      .toast{
        padding:11px 16px;
        border:1px solid rgba(255,255,255,.32);
        border-radius:14px;
        background:rgba(20,20,24,.35);
        backdrop-filter:blur(6px);
        -webkit-backdrop-filter:blur(6px);
        font-size:12px;
        font-weight:600;
        box-shadow:0 12px 28px rgba(0,0,0,.3)
      }
      .toast.ok{border-color:rgba(52,211,153,.75)}
      .toast.err{border-color:rgba(248,113,113,.8)}

      button{font:inherit;cursor:pointer;text-shadow:inherit}

    </style>
  </head>
  <body>
    <div class="bg-viewport" id="bgViewport">
      <div class="bg-stage" id="bgStage">
        <img class="bg-img" id="bgImg" src="https://images.unsplash.com/photo-1618005182384-a83a8bd57fbe?q=80&w=1080&auto=format&fit=crop" alt="">
        <video class="bg-video" id="bgVideo" muted loop autoplay playsinline webkit-playsinline preload="auto" disablepictureinpicture hidden></video>
        <div class="bg-overlay"></div>
      </div>
    </div>

    <main class="app">
      <div class="pwa-sync-banner" id="pwaSyncBanner" hidden>
        <div class="pwa-sync-text">
          <b>Chuyển dữ liệu sang Màn hình chính</b>
          Nhấn Nạp gói nếu bạn đã xuất dữ liệu từ trình duyệt Safari.
        </div>
        <div class="pwa-sync-actions">
          <button class="pwa-sync-btn" id="bannerImportBtn" type="button">Nạp gói</button>
          <button class="pwa-sync-close" id="bannerCloseBtn" type="button" aria-label="Đóng">×</button>
        </div>
      </div>

      <!-- PHÂN TRANG 1: NGHE NHẠC -->
      <div class="page active" id="pageMusic">
        <section class="card" id="nowCard">
          <div class="now-top">
            <div class="wave-box" id="waveBox">
              <svg viewBox="0 0 24 24"><path d="M9 18V5l12-2v13"/><circle cx="6" cy="18" r="3"/><circle cx="18" cy="16" r="3"/></svg>
              <div class="eq-bars"><i></i><i></i><i></i><i></i><i></i></div>
            </div>
            <div class="track-info">
              <div class="track-title" id="npTitle">Chưa phát bài nào</div>
              <div class="track-artist" id="npArtist">Nhấn Tách Video để chọn nhạc</div>
              <div class="badge-row">
                <button class="mix-pill" id="mixModeBtn" type="button" title="Chuyển chế độ trộn tiếng với ứng dụng khác">
                  <span id="mixModeLabel">Trộn chung app: Bật</span>
                </button>
                <button class="id-pill" id="identifyBtn" type="button" hidden>
                  <svg viewBox="0 0 24 24"><circle cx="11" cy="11" r="8"/><path d="m21 21-4.3-4.3"/></svg>
                  <span id="identifyLabel">Nhận diện tên bài</span>
                </button>
              </div>
            </div>
          </div>

          <div class="progress">
            <div class="seek" id="seek"><div class="seek-fill" id="seekFill"></div></div>
            <div class="time-row">
              <span id="curTime">0:00</span>
              <span id="durTime">0:00</span>
            </div>
          </div>

          <div class="controls">
            <button class="ctrl" id="shuffleBtn" aria-label="Ngẫu nhiên"><svg viewBox="0 0 24 24"><path d="M16 3h5v5M4 20 21 3M21 16v5h-5M15 15l6 6M4 4l5 5"/></svg></button>
            <button class="ctrl" id="prevBtn" aria-label="Bài trước"><svg viewBox="0 0 24 24"><path d="m19 20-10-8 10-8v16zM5 19V5"/></svg></button>
            <button class="ctrl play" id="playBtn" aria-label="Phát hoặc tạm dừng"><svg id="playIcon" viewBox="0 0 24 24"><path d="M8 5v14l11-7z"/></svg></button>
            <button class="ctrl" id="nextBtn" aria-label="Bài tiếp"><svg viewBox="0 0 24 24"><path d="m5 4 10 8-10 8V4zM19 5v14"/></svg></button>
            <button class="ctrl" id="repeatBtn" aria-label="Lặp lại"><svg viewBox="0 0 24 24"><path d="m17 1 4 4-4 4M3 11V9a4 4 0 0 1 4-4h14M7 23l-4-4 4-4m14-2v2a4 4 0 0 1-4 4H3"/></svg></button>
          </div>

          <div class="extras">
            <button class="extra" id="volBtn"><svg viewBox="0 0 24 24"><path d="M11 5 6 9H2v6h4l5 4V5zM15.5 8.5a5 5 0 0 1 0 7M19 5a10 10 0 0 1 0 14"/></svg><span>ÂM LƯỢNG</span></button>
            <button class="extra" id="bgBtn"><svg viewBox="0 0 24 24"><rect x="3" y="3" width="18" height="18" rx="3"/><circle cx="8.5" cy="8.5" r="1.5"/><path d="m21 15-5-5L5 21"/></svg><span>NỀN</span></button>
            <button class="extra" id="videoBtn"><svg viewBox="0 0 24 24"><rect x="3" y="5" width="14" height="14" rx="2"/><path d="m17 10 4-3v10l-4-3z"/></svg><span>TÁCH VIDEO</span></button>
          </div>
        </section>

        <div class="sec-title"><h3>Danh sách phát</h3><span class="count" id="listCount">0 bài</span></div>
        <div class="playlist" id="playlist"></div>
        <div class="empty" id="emptyState">
          <div class="ico-wrap"><svg viewBox="0 0 24 24"><path d="M9 18V5l12-2v13"/><circle cx="6" cy="18" r="3"/><circle cx="18" cy="16" r="3"/></svg></div>
          <p>Danh sách trống.<br>Nhấn <b>TÁCH VIDEO</b> để chọn video trong thư viện ảnh. Nhạc sẽ được lưu vĩnh viễn trên máy.</p>
        </div>
      </div>

      <!-- PHÂN TRANG 2: XEM VIDEO TỪ THƯ VIỆN ẢNH -->
      <div class="page" id="pageVideo">
        <section class="card vid-stage">
          <div class="vid-screen empty-stage" id="vidScreen">
            <canvas class="vid-ambient-canvas" id="vidAmbientCanvas" width="64" height="64" hidden></canvas>
            <video id="videoPlayer" controls playsinline webkit-playsinline preload="auto" hidden></video>
            <div class="vid-placeholder" id="vidPlaceholder">
              <svg viewBox="0 0 24 24"><rect x="3" y="5" width="14" height="14" rx="2"/><path d="m17 10 4-3v10l-4-3z"/></svg>
              <span>Chọn video từ thư viện ảnh trên thiết bị để xem tại đây</span>
            </div>
          </div>

          <div class="vid-now-bar">
            <div class="vid-now-info">
              <div class="vid-now-title" id="vidNowTitle">Trình phát Video</div>
              <div class="vid-now-sub" id="vidNowSub">Chưa có video nào đang mở</div>
            </div>
            <button class="btn-upload-vid" id="pickWatchVideoBtn" type="button">
              <svg viewBox="0 0 24 24"><path d="M12 5v14M5 12h14"/></svg>
              <span>Tải video lên</span>
            </button>
          </div>
        </section>

        <div class="sec-title"><h3>Album Video</h3><span class="count" id="vidCount">0 video</span></div>
        <div class="vid-album" id="videoList"></div>
        <div class="empty" id="videoEmpty">
          <div class="ico-wrap"><svg viewBox="0 0 24 24"><rect x="3" y="5" width="14" height="14" rx="2"/><path d="m17 10 4-3v10l-4-3z"/></svg></div>
          <p>Album video trống.<br>Nhấn <b>Tải video lên</b> để mở thư viện ảnh trên thiết bị. Video sẽ được lưu vĩnh viễn trên máy.</p>
        </div>
      </div>
    </main>

    <div class="sheet-backdrop" id="vidActionBackdrop" hidden>
      <div class="action-sheet" role="dialog" aria-modal="true">
        <div class="sheet-head">
          <div class="sheet-title" id="vidSheetTitle">Tùy chọn video</div>
          <div class="sheet-sub" id="vidSheetSub"></div>
        </div>
        <button class="sheet-btn" id="vidRenameAction" type="button">
          <svg viewBox="0 0 24 24"><path d="M12 20h9M16.5 3.5a2.1 2.1 0 0 1 3 3L7 19l-4 1 1-4Z"/></svg>
          <span>Đổi tên video</span>
        </button>
        <button class="sheet-btn danger" id="vidDeleteAction" type="button">
          <svg viewBox="0 0 24 24"><path d="M3 6h18M8 6V4a2 2 0 0 1 2-2h4a2 2 0 0 1 2 2v2m3 0v14a2 2 0 0 1-2 2H7a2 2 0 0 1-2-2V6h14Z"/></svg>
          <span>Xóa video</span>
        </button>
        <button class="sheet-btn cancel" id="vidCancelAction" type="button">Hủy</button>
      </div>
    </div>

    <div class="sheet-backdrop" id="syncSheetBackdrop" hidden>
      <div class="action-sheet" role="dialog" aria-modal="true">
        <div class="sheet-head">
          <div class="sheet-title">Đồng bộ sang Màn hình chính</div>
          <div class="sheet-sub">Trên iPhone/iPad, app trên Màn hình chính có bộ nhớ riêng. Xuất gói từ Safari rồi Nhập vào app trên Màn hình chính để giữ nguyên toàn bộ Nhạc, Video và Ảnh nền.</div>
        </div>
        <button class="sheet-btn primary" id="exportPackBtn" type="button">
          <svg viewBox="0 0 24 24"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4M17 8l-5-5-5 5M12 3v12"/></svg>
          <span>Xuất gói dữ liệu (Nhạc + Video + Nền)</span>
        </button>
        <button class="sheet-btn" id="importPackBtn" type="button">
          <svg viewBox="0 0 24 24"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4M7 10l5 5 5-5M12 15V3"/></svg>
          <span>Nhập gói dữ liệu vào máy này</span>
        </button>
        <button class="sheet-btn" id="runCleanNowBtn" type="button">
          <svg viewBox="0 0 24 24"><path d="M21 12a9 9 0 1 1-3-6.7L21 8"/><path d="M21 3v5h-5"/></svg>
          <span>Dọn rác & giải phóng bộ nhớ đệm</span>
        </button>
        <button class="sheet-btn cancel" id="closeSyncSheetBtn" type="button">Đóng</button>
      </div>
    </div>

    <div class="corner-dock" id="cornerDock" role="group" aria-label="Thanh điều hướng nhanh">
      <button class="dock-btn" id="pageSwitchBtn" type="button" aria-label="Chuyển phân trang">
        <svg id="switchIcon" viewBox="0 0 24 24"><rect x="3" y="5" width="14" height="14" rx="2"/><path d="m17 10 4-3v10l-4-3z"/></svg>
        <span id="switchLabel">Xem Video</span>
        <span class="corner-badge" id="switchBadge"></span>
      </button>
      <span class="dock-sep"></span>
      <button class="dock-btn clean-btn" id="syncDockBtn" type="button" aria-label="Đồng bộ sang Màn hình chính">
        <svg viewBox="0 0 24 24"><path d="M12 3v12M8 7l4-4 4 4M4 14v4a3 3 0 0 0 3 3h10a3 3 0 0 0 3-3v-4"/></svg>
        <span>MH chính</span>
      </button>
      <span class="dock-sep"></span>
      <button class="dock-btn clean-btn" id="cleanCacheBtn" type="button" aria-label="Giải phóng dung lượng không cần thiết">
        <svg viewBox="0 0 24 24"><path d="M21 12a9 9 0 1 1-3-6.7L21 8"/><path d="M21 3v5h-5"/></svg>
        <span>Dọn rác</span>
      </button>
    </div>

    <div class="toast-wrap" id="toastWrap"></div>
    <input type="file" id="audioExtractInput" accept="video/*,audio/*" multiple hidden>
    <input type="file" id="watchVideoInput" accept="video/*" multiple hidden>
    <input type="file" id="bgFileInput" accept="image/*,video/*" hidden>
    <input type="file" id="packFileInput" accept=".phantompack,application/octet-stream,*/*" hidden>

    <audio id="audio" preload="auto" playsinline webkit-playsinline x-webkit-airplay="allow"></audio>
    <audio id="bgKeepAlive" loop playsinline webkit-playsinline></audio>

    <script>
      "use strict";

      const $=s=>document.querySelector(s);

      const state={
        activePage:localStorage.getItem("phantom_active_page")||"music",
        mixWithOthers:localStorage.getItem("phantom_mix_audio")!=="0",
        playlist:[],
        currentIndex:-1,
        isPlaying:false,
        userPaused:false,
        lastKnownTime:0,
        shuffle:false,
        repeat:0,
        volume:1,
        nextId:1,
        auddToken:localStorage.getItem("audd_api_token")||"test",
        videos:[],
        currentVideoIndex:-1,
        nextVideoId:1,
        menuVideoIndex:-1,
        bgVideoState:null
      };

      /* ĐỒNG BỘ KÊNH ÂM THANH CHUNG VỚI TẤT CẢ ỨNG DỤNG KHÁC (MIX-WITH-OTHERS / AMBIENT + PLAYBACK) */
      function claimOSPlaybackSession() {
        try{
          if ("audioSession"in navigator) {
            /* ambient cho phép hòa tiếng chung với Game, TikTok, Facebook, YouTube mà không đá nhau */
            navigator.audioSession.type=state.mixWithOthers?"ambient":"playback";
          }
        }catch(e){}
      }
      claimOSPlaybackSession();

      const audio=$("#audio");
      const bgKeepAlive=$("#bgKeepAlive");
      let playAttemptToken=0;
      let bgHeartbeatTimer=0;
      let keepAliveAudioCtx=null;
      let keepAliveOsc=null;

      function ensureHardwareAudioKeepAlive() {
        try{
          const AudioCtx=window.AudioContext||window.webkitAudioContext;
          if (AudioCtx&&!keepAliveAudioCtx) {
            keepAliveAudioCtx=new AudioCtx();
            const osc=keepAliveAudioCtx.createOscillator();
            const gain=keepAliveAudioCtx.createGain();
            osc.type="sine";
            osc.frequency.value=20;
            gain.gain.value=0.00008;
            osc.connect(gain);
            gain.connect(keepAliveAudioCtx.destination);
            osc.start();
            keepAliveOsc=osc;
            keepAliveAudioCtx.onstatechange=()=>{
              if (!state.userPaused&&state.currentIndex>=0&&keepAliveAudioCtx.state!=="running") {
                keepAliveAudioCtx.resume().catch(()=>{});
              }
            };
          }
          if (keepAliveAudioCtx&&keepAliveAudioCtx.state!=="running") {
            keepAliveAudioCtx.resume().catch(()=>{});
          }
        }catch(e){}
      }

      (function initKeepAliveSilentWav() {
          try{
            const sampleRate=8000;
            const numSamples=8000;
            const buf=new ArrayBuffer(44+numSamples);
            const v=new DataView(buf);
            const ws=(o,s)=>{for(let i=0;i<s.length;i++)v.setUint8(o+i,s.charCodeAt(i));};
            ws(0,"RIFF");
            v.setUint32(4,36+numSamples,true);
            ws(8,"WAVE");
            ws(12,"fmt ");
            v.setUint32(16,16,true);
            v.setUint16(20,1,true);
            v.setUint16(22,1,true);
            v.setUint32(24,sampleRate,true);
            v.setUint32(28,sampleRate,true);
            v.setUint16(32,1,true);
            v.setUint16(34,8,true);
            ws(36,"data");
            v.setUint32(40,numSamples,true);
            for (let i=0;i<numSamples;i++)v.setUint8(44+i,128);

            let bin="";
            const bytes=new Uint8Array(buf);
            for (let i=0;i<bytes.length;i++)bin+=String.fromCharCode(bytes[i]);
            bgKeepAlive.src="data:audio/wav;base64,"+btoa(bin);
            bgKeepAlive.muted=false;
            bgKeepAlive.volume=0.001;
          }catch(e){}
      })();

      function startKeepAlivePulse() {
        claimOSPlaybackSession();
        ensureHardwareAudioKeepAlive();
        bgKeepAlive.muted=false;
        bgKeepAlive.volume=0.001;
        if (bgKeepAlive.src&&bgKeepAlive.paused) {
          bgKeepAlive.play().catch(()=>{});
        }
        if (!bgHeartbeatTimer) {
          bgHeartbeatTimer=setInterval(()=>{
              if (state.userPaused||state.currentIndex<0)return;
              claimOSPlaybackSession();
              if (keepAliveAudioCtx&&keepAliveAudioCtx.state!=="running") {
                keepAliveAudioCtx.resume().catch(()=>{});
              }
              if (audio.paused&&!audio.ended) {
                audio.play().catch(()=>{});
              }
              if (bgKeepAlive.src&&bgKeepAlive.paused) {
                bgKeepAlive.play().catch(()=>{});
              }
            },250);
        }
      }

      function stopKeepAlivePulse() {
        if (bgHeartbeatTimer) {
          clearInterval(bgHeartbeatTimer);
          bgHeartbeatTimer=0;
        }
        try{bgKeepAlive.pause();}catch(e){}
        try{
          if (keepAliveAudioCtx&&keepAliveAudioCtx.state==="running") {
            keepAliveAudioCtx.suspend().catch(()=>{});
          }
        }catch(e){}
      }

      const videoPlayer=$("#videoPlayer");
      const vidScreen=$("#vidScreen");
      const vidAmbientCanvas=$("#vidAmbientCanvas");
      const vidAmbientCtx=vidAmbientCanvas.getContext("2d");
      const pageMusic=$("#pageMusic");
      const pageVideo=$("#pageVideo");
      const nowCard=$("#nowCard");
      const pageSwitchBtn=$("#pageSwitchBtn");
      const syncDockBtn=$("#syncDockBtn");
      const cleanCacheBtn=$("#cleanCacheBtn");
      const switchIcon=$("#switchIcon");
      const switchLabel=$("#switchLabel");
      const switchBadge=$("#switchBadge");

      const pwaSyncBanner=$("#pwaSyncBanner");
      const syncSheetBackdrop=$("#syncSheetBackdrop");
      const packFileInput=$("#packFileInput");

      const playlistEl=$("#playlist");
      const emptyEl=$("#emptyState");
      const listCount=$("#listCount");
      const npTitle=$("#npTitle");
      const npArtist=$("#npArtist");
      const mixModeBtn=$("#mixModeBtn");
      const mixModeLabel=$("#mixModeLabel");
      const identifyBtn=$("#identifyBtn");
      const identifyLabel=$("#identifyLabel");
      const curTime=$("#curTime");
      const durTime=$("#durTime");
      const seek=$("#seek");
      const seekFill=$("#seekFill");
      const playIcon=$("#playIcon");
      const waveBox=$("#waveBox");

      const vidPlaceholder=$("#vidPlaceholder");
      const vidNowTitle=$("#vidNowTitle");
      const vidNowSub=$("#vidNowSub");
      const videoListEl=$("#videoList");
      const videoEmptyEl=$("#videoEmpty");
      const vidCount=$("#vidCount");

      const vidActionBackdrop=$("#vidActionBackdrop");
      const vidSheetTitle=$("#vidSheetTitle");
      const vidSheetSub=$("#vidSheetSub");

      const toastWrap=$("#toastWrap");
      const audioExtractInput=$("#audioExtractInput");
      const watchVideoInput=$("#watchVideoInput");
      const bgFileInput=$("#bgFileInput");
      const bgImg=$("#bgImg");
      const bgVideo=$("#bgVideo");

      function updateMixModeUI() {
        mixModeBtn.classList.toggle("exclusive",!state.mixWithOthers);
        mixModeLabel.textContent=state.mixWithOthers?"Trộn chung app: Bật":"Phát độc quyền: Bật";
      }
      updateMixModeUI();

      mixModeBtn.addEventListener("click",()=>{
          state.mixWithOthers=!state.mixWithOthers;
          try{localStorage.setItem("phantom_mix_audio",state.mixWithOthers?"1":"0");}catch(e){}
          updateMixModeUI();
          claimOSPlaybackSession();
          if (!state.userPaused&&state.currentIndex>=0) {
            forceResumeAudioNow();
          }
          toast(
            state.mixWithOthers
            ?"Đã bật Trộn chung app: Nhạc phát song song với Game, TikTok, Facebook..."
            :"Đã bật Phát độc quyền: Hiện tên bài trên Màn hình khóa.",
            "ok",
            3000
          );
      });

      (function initDynamicPWA() {
          try{
            const c=document.createElement("canvas");
            c.width=512;
            c.height=512;
            const ctx=c.getContext("2d");
            const grad=ctx.createLinearGradient(0,0,512,512);
            grad.addColorStop(0,"#1c1c26");
            grad.addColorStop(1,"#09090d");
            ctx.fillStyle=grad;
            ctx.fillRect(0,0,512,512);
            ctx.strokeStyle="#ffffff";
            ctx.lineWidth=28;
            ctx.lineCap="round";
            ctx.lineJoin="round";
            ctx.beginPath();
            ctx.moveTo(212,352);
            ctx.lineTo(212,148);
            ctx.lineTo(354,124);
            ctx.lineTo(354,308);
            ctx.stroke();
            ctx.beginPath();
            ctx.arc(174,352,38,0,Math.PI*2);
            ctx.stroke();
            ctx.beginPath();
            ctx.arc(316,328,38,0,Math.PI*2);
            ctx.stroke();

            const iconUrl=c.toDataURL("image/png");
            const touchEl=$("#appleTouchIcon");
            if (touchEl)touchEl.href=iconUrl;

            const manifest={
              name:"Music & Video Player",
              short_name:"Media",
              start_url:location.href,
              scope:"./",
              display:"standalone",
              background_color:"#09090b",
              theme_color:"#09090b",
              icons:[{src:iconUrl,sizes:"512x512",type:"image/png"}]
            };
            const mBlob=new Blob([JSON.stringify(manifest)],{type:"application/manifest+json"});
            const mEl=$("#pwaManifest");
            if (mEl)mEl.href=URL.createObjectURL(mBlob);
          }catch(e){}
      })();

      function isStandalonePWA() {
        return window.matchMedia("(display-mode: standalone)").matches||window.navigator.standalone===true;
      }

      function blobToDataURL(blob) {
        return new Promise((resolve,reject)=>{
            const reader=new FileReader();
            reader.onload=()=>resolve(reader.result);
            reader.onerror=()=>reject(reader.error);
            reader.readAsDataURL(blob);
        });
      }

      function encodePcmToCompactWavBlob(audioBuffer) {
        const srcRate=audioBuffer.sampleRate||44100;
        const targetRate=Math.min(srcRate,22050);
        const ratio=srcRate/targetRate;
        const numChannels=Math.min(2,audioBuffer.numberOfChannels||1);
        const numFrames=Math.floor(audioBuffer.length/ratio);
        const bytesPerSample=2;
        const blockAlign=numChannels*bytesPerSample;
        const byteRate=targetRate*blockAlign;
        const dataSize=numFrames*blockAlign;
        const buffer=new ArrayBuffer(44+dataSize);
        const view=new DataView(buffer);

        const writeStr=(offset,str)=>{
          for (let i=0;i<str.length;i++)view.setUint8(offset+i,str.charCodeAt(i));
        };

        writeStr(0,"RIFF");
        view.setUint32(4,36+dataSize,true);
        writeStr(8,"WAVE");
        writeStr(12,"fmt ");
        view.setUint32(16,16,true);
        view.setUint16(20,1,true);
        view.setUint16(22,numChannels,true);
        view.setUint32(24,targetRate,true);
        view.setUint32(28,byteRate,true);
        view.setUint16(32,blockAlign,true);
        view.setUint16(34,16,true);
        writeStr(36,"data");
        view.setUint32(40,dataSize,true);

        const channels=[];
        for (let ch=0;ch<numChannels;ch++) {
          channels.push(audioBuffer.getChannelData(ch));
        }

        let offset=44;
        for (let i=0;i<numFrames;i++) {
          const srcIdx=Math.min(audioBuffer.length-1,Math.floor(i*ratio));
          for (let ch=0;ch<numChannels;ch++) {
            const s=Math.max(-1,Math.min(1,channels[ch][srcIdx]));
            view.setInt16(offset,s<0?s*0x8000:s*0x7FFF,true);
            offset+=2;
          }
        }
        return new Blob([buffer],{type:"audio/wav"});
      }

      async function extractPureAudioFromMediaBlob(rawBlob,fileName,rawType) {
        const lowerName=(fileName||"").toLowerCase();
        const isPureAudio=/\.(wav|mp3|m4a|aac|ogg|flac)$/i.test(lowerName)||(rawType&&rawType.startsWith("audio/"));
        const AudioCtx=window.AudioContext||window.webkitAudioContext;

        if (isPureAudio) {
          const mime=guessMediaMimeType(fileName,rawType);
          const safeBlob=rawBlob.type===mime?rawBlob:new Blob([await rawBlob.arrayBuffer()],{type:mime});
          return{
            blob:safeBlob,
            mimeType:mime,
            fileName:fileName||("track_"+Date.now()+".m4a"),
            duration:0
          };
        }

        if (AudioCtx) {
          let ctx=null;
          try{
            const arrayBuf=await rawBlob.arrayBuffer();
            ctx=new AudioCtx();
            const decoded=await new Promise((resolve,reject)=>{
                const res=ctx.decodeAudioData(arrayBuf.slice(0),resolve,reject);
                if (res&&typeof res.then==="function") {
                  res.then(resolve).catch(reject);
                }
            });
            if (decoded&&decoded.duration>0.1) {
              const wavBlob=encodePcmToCompactWavBlob(decoded);
              const baseName=(fileName||"track").replace(/\.[^.]+$/,"");
              return{
                blob:wavBlob,
                mimeType:"audio/wav",
                fileName:baseName+".wav",
                duration:decoded.duration
              };
            }
          }catch(err) {
          }finally{
            if (ctx)ctx.close().catch(()=>{});
          }
        }

        const fallbackMime=guessMediaMimeType(fileName,rawType);
        const safeBlob=rawBlob.type===fallbackMime?rawBlob:new Blob([await rawBlob.arrayBuffer()],{type:fallbackMime});
        return{
          blob:safeBlob,
          mimeType:fallbackMime,
          fileName:fileName||("track_"+Date.now()+".mp4"),
          duration:0
        };
      }

      async function ensurePersistentAudioSrc(track) {
        if (!track)return"";
        if (track.dataUrl&&track.dataUrl.startsWith("data:")) {
          return track.dataUrl;
        }
        if (track.blob instanceof Blob) {
          if (track.blob.size<=32*1024*1024) {
            try{
              const dUrl=await blobToDataURL(track.blob);
              if (dUrl&&dUrl.startsWith("data:")) {
                track.dataUrl=dUrl;
                return dUrl;
              }
            }catch(e){}
          }
          return getMediaPlayableUrl(track,false,false);
        }
        return getMediaPlayableUrl(track,false,false);
      }

      function enforceMutedBackgroundVideo() {
        bgVideo.muted=true;
        bgVideo.defaultMuted=true;
        bgVideo.volume=0;
        bgVideo.loop=true;
        bgVideo.setAttribute("muted","");
        bgVideo.setAttribute("loop","");
        bgVideo.setAttribute("playsinline","");
        bgVideo.setAttribute("webkit-playsinline","");
      }

      enforceMutedBackgroundVideo();

      bgVideo.addEventListener("volumechange",()=>{
          if (!bgVideo.muted||bgVideo.volume>0) {
            bgVideo.muted=true;
            bgVideo.volume=0;
          }
      });

      bgVideo.addEventListener("ended",()=>{
          enforceMutedBackgroundVideo();
          try{bgVideo.currentTime=0;}catch(e){}
          bgVideo.play().catch(()=>{});
      });

      bgVideo.addEventListener("loadeddata",()=>{
          enforceMutedBackgroundVideo();
          if (!bgVideo.hidden&&!document.hidden) {
            bgVideo.play().catch(()=>{});
          }
      });

      bgVideo.addEventListener("error",()=>{
          if (state.bgVideoState&&state.bgVideoState.blob) {
            const freshUrl=getMediaPlayableUrl(state.bgVideoState,true,true);
            if (freshUrl) {
              enforceMutedBackgroundVideo();
              bgVideo.src=freshUrl;
              bgVideo.load();
              bgVideo.play().catch(()=>{});
            }
          }
      });

      function applyBackgroundVideo(item) {
        state.bgVideoState=item;
        enforceMutedBackgroundVideo();
        const url=getMediaPlayableUrl(item,true,false);
        if (!url)return;
        bgVideo.src=url;
        bgVideo.hidden=false;
        bgImg.hidden=true;
        bgVideo.load();
        bgVideo.play().catch(()=>{});
      }

      function clearBackgroundVideoState() {
        if (state.bgVideoState) {
          if (state.bgVideoState.url) {
            try{URL.revokeObjectURL(state.bgVideoState.url);}catch(e){}
          }
          state.bgVideoState=null;
        }
        bgVideo.pause();
        bgVideo.removeAttribute("src");
        bgVideo.load();
        bgVideo.hidden=true;
        bgImg.hidden=false;
      }

      let pulseRafId=0;
      let smoothPulse=0;

      function startAudioReactiveLoop() {
        if (pulseRafId||document.hidden)return;
        const tick=()=>{
          pulseRafId=0;
          if (document.hidden)return;
          const activeRow=playlistEl.querySelector(".track.playing");
          if (!state.isPlaying||!activeRow) {
            smoothPulse*=0.82;
            if (activeRow&&smoothPulse>0.01) {
              activeRow.style.setProperty("--audio-pulse",smoothPulse.toFixed(3));
              pulseRafId=requestAnimationFrame(tick);
            }else if(activeRow) {
              activeRow.style.setProperty("--audio-pulse","0");
            }
            return;
          }

          const t=(audio.currentTime||performance.now()*0.001)*3.6;
          const beat=Math.pow(Math.sin(t)*0.5+0.5,1.6)*0.68+(Math.sin(t*2.15+0.9)*0.5+0.5)*0.32;
          const targetEnergy=0.14+beat*0.82;

          const factor=targetEnergy>smoothPulse?0.24:0.14;
          smoothPulse+=(targetEnergy-smoothPulse)*factor;

          activeRow.style.setProperty("--audio-pulse",smoothPulse.toFixed(3));
          pulseRafId=requestAnimationFrame(tick);
        };
        pulseRafId=requestAnimationFrame(tick);
      }

      function stopAudioReactiveLoop() {
        if (pulseRafId) {
          cancelAnimationFrame(pulseRafId);
          pulseRafId=0;
        }
        smoothPulse=0;
        const activeRow=playlistEl.querySelector(".track.playing");
        if (activeRow) {
          activeRow.style.setProperty("--audio-pulse","0");
        }
      }

      let ambientRafId=0;

      function drawAmbientFrame() {
        if (vidAmbientCanvas.hidden||videoPlayer.hidden)return;
        try{
          if (videoPlayer.readyState>=2&&videoPlayer.videoWidth>0) {
            vidAmbientCtx.drawImage(videoPlayer,0,0,vidAmbientCanvas.width,vidAmbientCanvas.height);
          }
        }catch(e){}
      }

      function startAmbientLoop() {
        if (ambientRafId||document.hidden||vidAmbientCanvas.hidden)return;
        const step=()=>{
          ambientRafId=0;
          if (document.hidden||vidAmbientCanvas.hidden||videoPlayer.paused||videoPlayer.ended)return;
          drawAmbientFrame();
          ambientRafId=requestAnimationFrame(step);
        };
        ambientRafId=requestAnimationFrame(step);
      }

      function stopAmbientLoop() {
        if (ambientRafId) {
          cancelAnimationFrame(ambientRafId);
          ambientRafId=0;
        }
      }

      function detectActiveContentAspect(sourceEl,rawW,rawH) {
        if (!rawW||!rawH)return{aspect:0,cropped:false};
        try{
          const c=document.createElement("canvas");
          const sw=96;
          const sh=Math.max(1,Math.round(sw*(rawH/rawW)));
          c.width=sw;
          c.height=sh;
          const ctx=c.getContext("2d",{willReadFrequently:true});
          ctx.drawImage(sourceEl,0,0,sw,sh);
          const data=ctx.getImageData(0,0,sw,sh).data;

          const isRowDark=y=>{
            let brightPixels=0;
            for (let x=4;x<sw-4;x+=2) {
              const idx=(y*sw+x)*4;
              const lum=data[idx]*0.299+data[idx+1]*0.587+data[idx+2]*0.114;
              if (lum>22)brightPixels++;
            }
            return brightPixels<=2;
          };

          const isColDark=x=>{
            let brightPixels=0;
            for (let y=4;y<sh-4;y+=2) {
              const idx=(y*sw+x)*4;
              const lum=data[idx]*0.299+data[idx+1]*0.587+data[idx+2]*0.114;
              if (lum>22)brightPixels++;
            }
            return brightPixels<=2;
          };

          let top=0,bottom=sh-1,left=0,right=sw-1;
          while (top<sh*0.42&&isRowDark(top))top++;
          while (bottom>sh*0.58&&isRowDark(bottom))bottom--;
          while (left<sw*0.42&&isColDark(left))left++;
          while (right>sw*0.58&&isColDark(right))right--;

          const activeW=Math.max(1,right-left+1);
          const activeH=Math.max(1,bottom-top+1);
          const rawAspect=rawW/rawH;
          const activeAspect=(activeW/sw*rawW)/(activeH/sh*rawH);
          const hasSignificantLetterbox=Math.abs(activeAspect-rawAspect)/rawAspect>0.12;

          return{
            aspect:hasSignificantLetterbox?activeAspect:rawAspect,
            cropped:hasSignificantLetterbox
          };
        }catch(e) {
          return{aspect:rawW/rawH,cropped:false};
        }
      }

      function applyVideoAspectLayout(width,height,contentAspect=0,isCropped=false) {
        vidScreen.classList.remove("empty-stage","has-crop","portrait-stage");
        vidScreen.style.removeProperty("aspect-ratio");
        videoPlayer.style.removeProperty("aspect-ratio");
        stopAmbientLoop();
        vidAmbientCanvas.hidden=true;

        const effectiveAspect=contentAspect>0?contentAspect:(width>0&&height>0?width/height:0);
        if (effectiveAspect>0) {
          if (isCropped) {
            vidScreen.classList.add("has-crop");
            vidScreen.style.aspectRatio=effectiveAspect.toFixed(4);
          }else if(effectiveAspect<1) {
            vidScreen.classList.add("portrait-stage");
            vidAmbientCanvas.hidden=false;
            drawAmbientFrame();
            if (!videoPlayer.paused)startAmbientLoop();
          }else{
            vidScreen.style.aspectRatio=`${width} / ${height}`;
          }
        }
      }

      function resetVideoStageLayout() {
        stopAmbientLoop();
        vidAmbientCanvas.hidden=true;
        vidScreen.classList.add("empty-stage");
        vidScreen.classList.remove("has-crop","portrait-stage");
        vidScreen.style.removeProperty("aspect-ratio");
        videoPlayer.style.removeProperty("aspect-ratio");
      }

      function updateCornerSwitchUI() {
        const isVideo=state.activePage==="video";
        if (isVideo) {
          switchIcon.innerHTML='<path d="M9 18V5l12-2v13"/><circle cx="6" cy="18" r="3"/><circle cx="18" cy="16" r="3"/>';
          switchLabel.textContent="Nghe nhạc";
          switchBadge.textContent=state.playlist.length?String(state.playlist.length):"";
        }else{
          switchIcon.innerHTML='<rect x="3" y="5" width="14" height="14" rx="2"/><path d="m17 10 4-3v10l-4-3z"/>';
          switchLabel.textContent="Xem Video";
          switchBadge.textContent=state.videos.length?String(state.videos.length):"";
        }
      }

      function switchPage(target,save=true) {
        state.activePage=target==="video"?"video":"music";
        const isVideo=state.activePage==="video";
        pageMusic.classList.toggle("active",!isVideo);
        pageVideo.classList.toggle("active",isVideo);

        if (!isVideo&&!videoPlayer.paused) {
          videoPlayer.pause();
        }
        if (isVideo&&state.currentVideoIndex>=0) {
          const vid=state.videos[state.currentVideoIndex];
          if (vid) {
            const savedTime=videoPlayer.currentTime||0;
            preloadVideoAtIndex(state.currentVideoIndex,true,savedTime);
          }
        }
        if (save) {
          try{localStorage.setItem("phantom_active_page",state.activePage);}catch(e){}
        }
        updateCornerSwitchUI();
        window.scrollTo({top:0,behavior:"smooth"});
      }

      pageSwitchBtn.addEventListener("click",()=>{
          switchPage(state.activePage==="music"?"video":"music");
      });

      const GENERIC_SUBTITLES=new Set([
          "âm thanh trích từ video",
          "tệp âm thanh",
          "âm thanh trích xuất"
      ]);

      function cleanSubtitle(text) {
        const v=String(text||"").trim();
        return GENERIC_SUBTITLES.has(v.toLowerCase())?"":v;
      }

      function forceResumeAudioNow() {
        if (state.userPaused||state.currentIndex<0)return;
        claimOSPlaybackSession();
        ensureHardwareAudioKeepAlive();
        startKeepAlivePulse();

        if (audio.src&&!audio.error) {
          if (audio.paused&&!audio.ended) {
            audio.play().catch(()=>{});
          }
        }
      }

      function scheduleInterruptionRecovery() {
        if (state.userPaused||state.currentIndex<0)return;
        const delays=[0,40,120,250,450,750,1200,1800,2500];
        delays.forEach(ms=>{
            setTimeout(()=>{
                if (!state.userPaused&&state.currentIndex>=0) {
                  forceResumeAudioNow();
                }
              },ms);
        });
      }

      document.addEventListener("visibilitychange",()=>{
          if (document.hidden) {
            stopAudioReactiveLoop();
            stopAmbientLoop();
            if (!bgVideo.hidden&&!bgVideo.paused) {
              bgVideo.pause();
            }
            if (!videoPlayer.hidden&&!videoPlayer.paused) {
              videoPlayer.pause();
            }
            if (!state.userPaused&&state.currentIndex>=0) {
              scheduleInterruptionRecovery();
            }
          }else{
            if (state.currentIndex>=0&&state.playlist[state.currentIndex]) {
              if (!state.userPaused) {
                forceResumeAudioNow();
              }
            }

            if (state.currentVideoIndex>=0&&state.videos[state.currentVideoIndex]) {
              const curPos=videoPlayer.currentTime||0;
              if (videoPlayer.error||videoPlayer.readyState<2) {
                preloadVideoAtIndex(state.currentVideoIndex,true,curPos);
              }
            }

            if (state.bgVideoState&&!bgVideo.hidden) {
              enforceMutedBackgroundVideo();
              if (!bgVideo.src||bgVideo.error||bgVideo.readyState===0) {
                const freshUrl=getMediaPlayableUrl(state.bgVideoState,true,true);
                if (freshUrl) {
                  bgVideo.src=freshUrl;
                  bgVideo.load();
                }
              }
              if (bgVideo.paused) {
                bgVideo.play().catch(()=>{});
              }
            }

            if (state.isPlaying)startAudioReactiveLoop();
            if (!videoPlayer.paused&&!vidAmbientCanvas.hidden)startAmbientLoop();
          }
      });

      window.addEventListener("blur",()=>{
          if (!state.userPaused&&state.currentIndex>=0) {
            scheduleInterruptionRecovery();
          }
      });

      window.addEventListener("focus",()=>{
          if (!state.userPaused&&state.currentIndex>=0) {
            forceResumeAudioNow();
          }
      });

      window.addEventListener("pageshow",()=>{
          if (!state.userPaused&&state.currentIndex>=0) {
            forceResumeAudioNow();
          }
          if (state.isPlaying&&!document.hidden)startAudioReactiveLoop();
      });

      window.addEventListener("pagehide",()=>{
          stopAudioReactiveLoop();
          stopAmbientLoop();
          if (!state.userPaused&&state.currentIndex>=0) {
            scheduleInterruptionRecovery();
          }
      });

      const DB_NAME="phantom_music_vault_v1";
      const DB_VERSION=3;
      const STORE_TRACKS="tracks";
      const STORE_META="meta";
      const STORE_VIDEOS="videos";
      const STORE_VIDEO_META="video_meta";
      const STORE_CHUNKS="media_chunks";
      const CHUNK_SIZE=8*1024*1024;
      let dbPromise=null;

      function requestPersistentStorage() {
        if (navigator.storage&&navigator.storage.persist) {
          navigator.storage.persist().catch(()=>{});
        }
      }

      function guessMediaMimeType(fileName,rawType) {
        if (rawType&&(rawType.startsWith("audio/")||rawType.startsWith("video/"))&&rawType!=="application/octet-stream") {
          return rawType;
        }
        const ext=(fileName||"").split(".").pop().toLowerCase();
        const map={
          wav:"audio/wav",
          m4a:"audio/mp4",
          mp3:"audio/mpeg",
          aac:"audio/aac",
          ogg:"audio/ogg",
          flac:"audio/flac",
          mp4:"video/mp4",
          m4v:"video/mp4",
          mov:"video/quicktime",
          webm:"video/webm"
        };
        return map[ext]||"audio/wav";
      }

      function guessVideoMimeType(fileName,rawType) {
        if (rawType&&rawType.startsWith("video/")&&rawType!=="application/octet-stream")return rawType;
        const ext=(fileName||"").split(".").pop().toLowerCase();
        const map={
          mp4:"video/mp4",
          m4v:"video/mp4",
          mov:"video/quicktime",
          webm:"video/webm",
          avi:"video/x-msvideo"
        };
        return map[ext]||"video/mp4";
      }

      function openMusicDB() {
        if (dbPromise)return dbPromise;
        dbPromise=new Promise((resolve,reject)=>{
            let req;
            try{
              req=indexedDB.open(DB_NAME,DB_VERSION);
            }catch(err) {
              dbPromise=null;
              reject(err);
              return;
            }

            req.onupgradeneeded=e=>{
              const db=e.target.result;
              if (!db.objectStoreNames.contains(STORE_TRACKS)) {
                db.createObjectStore(STORE_TRACKS,{keyPath:"id"});
              }
              if (!db.objectStoreNames.contains(STORE_META)) {
                db.createObjectStore(STORE_META,{keyPath:"key"});
              }
              if (!db.objectStoreNames.contains(STORE_VIDEOS)) {
                db.createObjectStore(STORE_VIDEOS,{keyPath:"id"});
              }
              if (!db.objectStoreNames.contains(STORE_VIDEO_META)) {
                db.createObjectStore(STORE_VIDEO_META,{keyPath:"key"});
              }
              if (!db.objectStoreNames.contains(STORE_CHUNKS)) {
                db.createObjectStore(STORE_CHUNKS,{keyPath:"key"});
              }
            };

            req.onsuccess=()=>{
              const db=req.result;
              db.onversionchange=()=>{
                try{db.close();}catch(e){}
                dbPromise=null;
              };
              db.onclose=()=>{
                dbPromise=null;
              };
              resolve(db);
            };

            req.onerror=()=>{
              dbPromise=null;
              reject(req.error);
            };

            req.onblocked=()=>{
              dbPromise=null;
              reject(new Error("DatabaseBlocked"));
            };
        });
        return dbPromise;
      }

      async function exportFullMediaPack() {
        toast("Đang đóng gói Nhạc, Video và Ảnh nền...","info",2600);
        try{
          const encoder=new TextEncoder();
          const manifest={
            version:1,
            exportedAt:Date.now(),
            activePage:state.activePage,
            shuffle:state.shuffle,
            repeat:state.repeat,
            volume:state.volume,
            bgImage:null,
            bgVideo:null,
            tracks:[],
            videos:[]
          };
          const binaryBlobs=[];
          let byteOffset=0;

          if (state.bgVideoState&&state.bgVideoState.blob instanceof Blob) {
            const b=state.bgVideoState.blob;
            manifest.bgVideo={
              fileName:state.bgVideoState.fileName||"bg_video.mp4",
              mimeType:state.bgVideoState.mimeType||b.type||"video/mp4",
              offset:byteOffset,
              size:b.size
            };
            binaryBlobs.push(b);
            byteOffset+=b.size;
          }else{
            const savedBg=localStorage.getItem("phantom_bg");
            if (savedBg) {
              manifest.bgImage=savedBg;
            }
          }

          for (const trk of state.playlist) {
            if (!(trk.blob instanceof Blob))continue;
            const b=trk.blob;
            manifest.tracks.push({
                title:trk.title,
                artist:cleanSubtitle(trk.artist),
                duration:trk.duration||0,
                fromVideo:!!trk.fromVideo,
                customNamed:!!trk.customNamed,
                fileName:trk.fileName||"track.wav",
                mimeType:trk.mimeType||b.type||"audio/wav",
                offset:byteOffset,
                size:b.size
            });
            binaryBlobs.push(b);
            byteOffset+=b.size;
          }

          for (const vid of state.videos) {
            if (!(vid.blob instanceof Blob))continue;
            const b=vid.blob;
            manifest.videos.push({
                title:vid.title,
                customNamed:!!vid.customNamed,
                duration:vid.duration||0,
                width:vid.width||0,
                height:vid.height||0,
                contentAspect:vid.contentAspect||0,
                isCropped:!!vid.isCropped,
                poster:vid.poster||"",
                fileName:vid.fileName||"video.mp4",
                mimeType:vid.mimeType||b.type||"video/mp4",
                offset:byteOffset,
                size:b.size
            });
            binaryBlobs.push(b);
            byteOffset+=b.size;
          }

          const magic=encoder.encode("PHANTOMPACK1");
          const headerBytes=encoder.encode(JSON.stringify(manifest));
          const lenBuf=new ArrayBuffer(4);
          new DataView(lenBuf).setUint32(0,headerBytes.byteLength,true);

          const packBlob=new Blob([magic,lenBuf,headerBytes,...binaryBlobs],{type:"application/octet-stream"});
          const fileName="Media_ManHinhChinh_"+new Date().toISOString().slice(0,10)+".phantompack";

          if (navigator.canShare&&typeof File==="function") {
            const shareFile=new File([packBlob],fileName,{type:"application/octet-stream"});
            if (navigator.canShare({files:[shareFile]})) {
              try{
                await navigator.share({
                    files:[shareFile],
                    title:"Gói dữ liệu Media"
                });
                toast("Đã xuất gói dữ liệu! Hãy chọn 'Lưu vào Tệp' để nạp vào app Màn hình chính.","ok",3600);
                return;
              }catch(shareErr) {
                if (shareErr&&shareErr.name==="AbortError")return;
              }
            }
          }

          const dlUrl=URL.createObjectURL(packBlob);
          const a=document.createElement("a");
          a.href=dlUrl;
          a.download=fileName;
          document.body.appendChild(a);
          a.click();
          a.remove();
          setTimeout(()=>URL.revokeObjectURL(dlUrl),15000);
          toast("Đã tải gói dữ liệu về Tệp! Mở app trên Màn hình chính và chọn Nhập gói.","ok",3800);
        }catch(err) {
          toast("Không thể đóng gói dữ liệu trên thiết bị này.","err",3000);
        }
      }

      async function importFullMediaPack(file) {
        if (!file)return;
        toast("Đang khôi phục Nhạc, Video và Ảnh nền...","info",3000);
        try{
          const magicBuf=await file.slice(0,16).arrayBuffer();
          const magicStr=new TextDecoder().decode(new Uint8Array(magicBuf,0,12));
          if (magicStr!=="PHANTOMPACK1") {
            toast("Tệp không phải gói dữ liệu hợp lệ.","err");
            return;
          }
          const headerLen=new DataView(magicBuf).getUint32(12,true);
          const headerBuf=await file.slice(16,16+headerLen).arrayBuffer();
          const manifest=JSON.parse(new TextDecoder().decode(headerBuf));
          const payloadStart=16+headerLen;

          if (manifest.bgVideo&&manifest.bgVideo.size>0) {
            const bSlice=file.slice(payloadStart+manifest.bgVideo.offset,payloadStart+manifest.bgVideo.offset+manifest.bgVideo.size);
            const bgFile=new File([bSlice],manifest.bgVideo.fileName||"bg_video.mp4",{type:manifest.bgVideo.mimeType||"video/mp4"});
            await dbSaveBackgroundVideo(bgFile);
            try{localStorage.removeItem("phantom_bg");}catch(e){}
          }else if(manifest.bgImage) {
            await dbClearBackgroundVideo();
            try{localStorage.setItem("phantom_bg",manifest.bgImage);}catch(e){}
            bgImg.src=manifest.bgImage;
          }

          for (const trkMeta of (manifest.tracks||[])) {
            if (!trkMeta.size)continue;
            const rawSlice=file.slice(payloadStart+trkMeta.offset,payloadStart+trkMeta.offset+trkMeta.size);
            const extracted=await extractPureAudioFromMediaBlob(rawSlice,trkMeta.fileName,trkMeta.mimeType);
            const item={
              id:state.nextId++,
              url:"",
              dataUrl:"",
              blob:extracted.blob,
              chunkCount:0,
              fileName:extracted.fileName,
              mimeType:extracted.mimeType,
              title:trkMeta.title||("Bản nhạc "+(state.playlist.length+1)),
              artist:cleanSubtitle(trkMeta.artist),
              duration:trkMeta.duration||extracted.duration||0,
              objectURL:false,
              fromVideo:!!trkMeta.fromVideo,
              customNamed:!!trkMeta.customNamed
            };
            await ensurePersistentAudioSrc(item);
            state.playlist.push(item);
            await dbSaveTrack(item,true);
          }

          for (const vidMeta of (manifest.videos||[])) {
            if (!vidMeta.size)continue;
            const mime=guessVideoMimeType(vidMeta.fileName,vidMeta.mimeType);
            const rawBuf=await file.slice(payloadStart+vidMeta.offset,payloadStart+vidMeta.offset+vidMeta.size).arrayBuffer();
            const safeBlob=new Blob([rawBuf],{type:mime});
            const url=URL.createObjectURL(safeBlob);
            const item={
              id:state.nextVideoId++,
              title:vidMeta.title||("Video "+(state.videos.length+1)),
              customNamed:!!vidMeta.customNamed,
              size:safeBlob.size,
              duration:vidMeta.duration||0,
              width:vidMeta.width||0,
              height:vidMeta.height||0,
              contentAspect:vidMeta.contentAspect||0,
              isCropped:!!vidMeta.isCropped,
              poster:vidMeta.poster||"",
              fileName:vidMeta.fileName||("video_"+Date.now()+".mp4"),
              mimeType:mime,
              chunkCount:0,
              blob:safeBlob,
              url
            };
            state.videos.push(item);
            await dbSaveVideo(item,true);
          }

          syncSequentialTitles();
          syncSequentialVideoTitles(true);
          await dbSaveAppState();
          await dbSaveVideoMeta();

          renderPlaylist();
          renderVideoList();
          updateCornerSwitchUI();

          if (state.currentIndex<0&&state.playlist.length) {
            await preloadTrackAtIndex(0);
          }
          if (state.currentVideoIndex<0&&state.videos.length) {
            preloadVideoAtIndex(0);
          }

          pwaSyncBanner.hidden=true;
          toast(`Đã nạp thành công ${manifest.tracks?.length||0} bài nhạc, ${manifest.videos?.length||0} video & nền!`,"ok",3600);
        }catch(err) {
          toast("Lỗi khi đọc gói dữ liệu.","err",3000);
        }
      }

      async function dbSaveBackgroundVideo(file) {
        const mime=guessVideoMimeType(file.name,file.type);
        const rawBuffer=await file.arrayBuffer();
        const safeBlob=new Blob([rawBuffer],{type:mime});

        const oldChunkCount=state.bgVideoState?.chunkCount||0;
        if (oldChunkCount>0) {
          await deleteBlobChunks("bgvid",1,oldChunkCount);
        }

        const chunkCount=await writeBlobInChunks("bgvid",1,safeBlob);
        const db=await openMusicDB();
        await new Promise((resolve,reject)=>{
            const tx=db.transaction(STORE_META,"readwrite");
            tx.objectStore(STORE_META).put({
                key:"bg_video",
                fileName:file.name||"bg_video.mp4",
                mimeType:mime,
                chunkCount
            });
            tx.oncomplete=()=>resolve();
            tx.onerror=()=>reject(tx.error);
        });

        clearBackgroundVideoState();
        const item={
          id:1,
          fileName:file.name||"bg_video.mp4",
          mimeType:mime,
          chunkCount,
          blob:safeBlob,
          url:""
        };
        applyBackgroundVideo(item);
      }

      async function dbClearBackgroundVideo() {
        const oldChunkCount=state.bgVideoState?.chunkCount||0;
        clearBackgroundVideoState();
        try{
          const db=await openMusicDB();
          const meta=await new Promise(resolve=>{
              const tx=db.transaction(STORE_META,"readonly");
              const req=tx.objectStore(STORE_META).get("bg_video");
              req.onsuccess=()=>resolve(req.result||null);
              req.onerror=()=>resolve(null);
          });
          const count=Math.max(oldChunkCount,meta?.chunkCount||0);
          if (count>0) {
            await deleteBlobChunks("bgvid",1,count);
          }
          await new Promise(resolve=>{
              const tx=db.transaction(STORE_META,"readwrite");
              tx.objectStore(STORE_META).delete("bg_video");
              tx.oncomplete=()=>resolve();
              tx.onerror=()=>resolve();
          });
        }catch(e){}
      }

      async function restoreSavedBackground() {
        try{
          const db=await openMusicDB();
          const bgMeta=await new Promise(resolve=>{
              const tx=db.transaction(STORE_META,"readonly");
              const req=tx.objectStore(STORE_META).get("bg_video");
              req.onsuccess=()=>resolve(req.result||null);
              req.onerror=()=>resolve(null);
          });

          if (bgMeta&&bgMeta.chunkCount>0) {
            const mime=guessVideoMimeType(bgMeta.fileName,bgMeta.mimeType);
            const blob=await readBlobFromChunks("bgvid",1,bgMeta.chunkCount,mime);
            if (blob&&blob.size>0) {
              applyBackgroundVideo({
                  id:1,
                  fileName:bgMeta.fileName||"bg_video.mp4",
                  mimeType:mime,
                  chunkCount:bgMeta.chunkCount,
                  blob,
                  url:""
              });
              return;
            }
          }
        }catch(e){}

        try{
          const saved=localStorage.getItem("phantom_bg");
          if (saved) {
            bgImg.src=saved;
          }
        }catch(error){}
      }

      async function cleanupUnusedStorage() {
        cleanCacheBtn.classList.add("cleaning");
        let freedBytes=0;
        let removedItems=0;

        try{
          const db=await openMusicDB();
          const validChunkKeys=new Set();

          const trackRecords=await new Promise(resolve=>{
              const tx=db.transaction(STORE_TRACKS,"readonly");
              const req=tx.objectStore(STORE_TRACKS).getAll();
              req.onsuccess=()=>resolve(req.result||[]);
              req.onerror=()=>resolve([]);
          });

          const videoRecords=await new Promise(resolve=>{
              const tx=db.transaction(STORE_VIDEOS,"readonly");
              const req=tx.objectStore(STORE_VIDEOS).getAll();
              req.onsuccess=()=>resolve(req.result||[]);
              req.onerror=()=>resolve([]);
          });

          const bgVideoMeta=await new Promise(resolve=>{
              const tx=db.transaction(STORE_META,"readonly");
              const req=tx.objectStore(STORE_META).get("bg_video");
              req.onsuccess=()=>resolve(req.result||null);
              req.onerror=()=>resolve(null);
          });

          if (bgVideoMeta&&bgVideoMeta.chunkCount>0) {
            for (let i=0;i<bgVideoMeta.chunkCount;i++)validChunkKeys.add(`bgvid_1_${i}`);
          }

          const activeTrackIds=new Set(state.playlist.map(t=>t.id));
          const activeVideoIds=new Set(state.videos.map(v=>v.id));

          for (const rec of trackRecords) {
            if (!activeTrackIds.has(rec.id)) {
              await new Promise(r=>{
                  const tx=db.transaction(STORE_TRACKS,"readwrite");
                  tx.objectStore(STORE_TRACKS).delete(rec.id);
                  tx.oncomplete=()=>r();
                  tx.onerror=()=>r();
              });
              removedItems++;
            }else{
              const count=Math.max(1,rec.chunkCount||1);
              for (let i=0;i<count;i++)validChunkKeys.add(`trk_${rec.id}_${i}`);
            }
          }

          for (const rec of videoRecords) {
            if (!activeVideoIds.has(rec.id)) {
              await new Promise(r=>{
                  const tx=db.transaction(STORE_VIDEOS,"readwrite");
                  tx.objectStore(STORE_VIDEOS).delete(rec.id);
                  tx.oncomplete=()=>r();
                  tx.onerror=()=>r();
              });
              removedItems++;
            }else{
              const count=Math.max(1,rec.chunkCount||1);
              for (let i=0;i<count;i++)validChunkKeys.add(`vid_${rec.id}_${i}`);
            }
          }

          const allChunkKeys=await new Promise(resolve=>{
              const tx=db.transaction(STORE_CHUNKS,"readonly");
              const req=tx.objectStore(STORE_CHUNKS).getAllKeys();
              req.onsuccess=()=>resolve(req.result||[]);
              req.onerror=()=>resolve([]);
          });

          for (const key of allChunkKeys) {
            if (!validChunkKeys.has(key)) {
              const chunkObj=await new Promise(resolve=>{
                  const tx=db.transaction(STORE_CHUNKS,"readonly");
                  const req=tx.objectStore(STORE_CHUNKS).get(key);
                  req.onsuccess=()=>resolve(req.result||null);
                  req.onerror=()=>resolve(null);
              });
              if (chunkObj&&chunkObj.data) {
                freedBytes+=(chunkObj.data.byteLength||chunkObj.data.size||0);
              }
              await new Promise(resolve=>{
                  const tx=db.transaction(STORE_CHUNKS,"readwrite");
                  tx.objectStore(STORE_CHUNKS).delete(key);
                  tx.oncomplete=()=>resolve();
                  tx.onerror=()=>resolve();
              });
              removedItems++;
            }
          }

          state.videos.forEach((vid,idx)=>{
              if (idx!==state.currentVideoIndex&&vid.url) {
                try{URL.revokeObjectURL(vid.url);}catch(e){}
                vid.url="";
              }
          });
          state.playlist.forEach((trk,idx)=>{
              if (idx!==state.currentIndex&&trk.url) {
                try{URL.revokeObjectURL(trk.url);}catch(e){}
                trk.url="";
              }
          });

          if ("caches"in window) {
            const cacheNames=await caches.keys();
            for (const name of cacheNames) {
              await caches.delete(name);
              removedItems++;
            }
          }

          if (freedBytes>0||removedItems>0) {
            const sizeTxt=freedBytes>0?` (${fmtBytes(freedBytes)})`:"";
            toast(`Đã giải phóng${sizeTxt} dung lượng thừa & làm gọn bộ nhớ.`,"ok",3000);
          }else{
            toast("Bộ nhớ đã sạch, giải phóng RAM đệm thành công.","ok",2500);
          }
        }catch(err) {
          toast("Đã làm gọn bộ nhớ tạm của trình phát.","ok",2400);
        }finally{
          setTimeout(()=>cleanCacheBtn.classList.remove("cleaning"),450);
        }
      }

      cleanCacheBtn.addEventListener("click",()=>{
          cleanupUnusedStorage();
      });

      syncDockBtn.addEventListener("click",()=>{
          syncSheetBackdrop.hidden=false;
      });

      $("#closeSyncSheetBtn").addEventListener("click",()=>{
          syncSheetBackdrop.hidden=true;
      });

      syncSheetBackdrop.addEventListener("click",e=>{
          if (e.target===syncSheetBackdrop)syncSheetBackdrop.hidden=true;
      });

      $("#exportPackBtn").addEventListener("click",()=>{
          syncSheetBackdrop.hidden=true;
          exportFullMediaPack();
      });

      $("#importPackBtn").addEventListener("click",()=>{
          syncSheetBackdrop.hidden=true;
          packFileInput.value="";
          packFileInput.click();
      });

      $("#bannerImportBtn").addEventListener("click",()=>{
          packFileInput.value="";
          packFileInput.click();
      });

      $("#bannerCloseBtn").addEventListener("click",()=>{
          pwaSyncBanner.hidden=true;
      });

      $("#runCleanNowBtn").addEventListener("click",()=>{
          syncSheetBackdrop.hidden=true;
          cleanupUnusedStorage();
      });

      packFileInput.addEventListener("change",e=>{
          const file=e.target.files&&e.target.files[0];
          if (file)importFullMediaPack(file);
      });

      async function writeBlobInChunks(prefix,id,blob) {
        const db=await openMusicDB();
        const totalChunks=Math.max(1,Math.ceil(blob.size/CHUNK_SIZE));
        for (let i=0;i<totalChunks;i++) {
          const start=i*CHUNK_SIZE;
          const end=Math.min(blob.size,start+CHUNK_SIZE);
          const partBuffer=await blob.slice(start,end).arrayBuffer();
          await new Promise((resolve,reject)=>{
              const tx=db.transaction(STORE_CHUNKS,"readwrite");
              tx.objectStore(STORE_CHUNKS).put({
                  key:`${prefix}_${id}_${i}`,
                  data:partBuffer
              });
              tx.oncomplete=()=>resolve();
              tx.onerror=()=>reject(tx.error||new Error("ChunkWriteError"));
          });
        }
        return totalChunks;
      }

      async function readBlobFromChunks(prefix,id,totalChunks,mimeType) {
        const db=await openMusicDB();
        const safeMime=mimeType||"video/mp4";
        const parts=[];
        for (let i=0;i<totalChunks;i++) {
          const part=await new Promise((resolve,reject)=>{
              const tx=db.transaction(STORE_CHUNKS,"readonly");
              const req=tx.objectStore(STORE_CHUNKS).get(`${prefix}_${id}_${i}`);
              req.onsuccess=()=>resolve(req.result?req.result.data:null);
              req.onerror=()=>reject(req.error);
          });
          if (!part)return null;
          parts.push(part);
        }
        return new Blob(parts,{type:safeMime});
      }

      async function deleteBlobChunks(prefix,id,totalChunks) {
        try{
          const db=await openMusicDB();
          const count=Math.max(1,totalChunks||1);
          const tx=db.transaction(STORE_CHUNKS,"readwrite");
          const store=tx.objectStore(STORE_CHUNKS);
          for (let i=0;i<count;i++) {
            store.delete(`${prefix}_${id}_${i}`);
          }
        }catch(e){}
      }

      function probeVideoAsset(videoUrl) {
        return new Promise(resolve=>{
            const tempVid=document.createElement("video");
            tempVid.muted=true;
            tempVid.playsInline=true;
            tempVid.setAttribute("webkit-playsinline","true");
            tempVid.preload="auto";
            tempVid.src=videoUrl;

            let settled=false;
            const finish=result=>{
              if (settled)return;
              settled=true;
              try{
                tempVid.pause();
                tempVid.removeAttribute("src");
                tempVid.load();
              }catch(e){}
              resolve(result);
            };

            const timer=setTimeout(()=>finish({
                  poster:"",
                  width:tempVid.videoWidth||0,
                  height:tempVid.videoHeight||0,
                  contentAspect:0,
                  isCropped:false,
                  duration:Number.isFinite(tempVid.duration)?tempVid.duration:0
              }),3500);

            tempVid.onloadeddata=()=>{
              try{
                tempVid.currentTime=Math.min(0.25,(tempVid.duration||1)*0.08);
              }catch(e) {
                clearTimeout(timer);
                finish({
                    poster:"",
                    width:tempVid.videoWidth||0,
                    height:tempVid.videoHeight||0,
                    contentAspect:0,
                    isCropped:false,
                    duration:Number.isFinite(tempVid.duration)?tempVid.duration:0
                });
              }
            };

            tempVid.onseeked=()=>{
              try{
                const w=tempVid.videoWidth||0;
                const h=tempVid.videoHeight||0;
                const dur=Number.isFinite(tempVid.duration)?tempVid.duration:0;
                const detected=detectActiveContentAspect(tempVid,w,h);
                const cw=w||320;
                const ch=h||320;
                const scale=Math.min(1,280/Math.max(cw,ch));
                const canvas=document.createElement("canvas");
                canvas.width=Math.max(1,Math.round(cw*scale));
                canvas.height=Math.max(1,Math.round(ch*scale));
                canvas.getContext("2d").drawImage(tempVid,0,0,canvas.width,canvas.height);
                const dataUrl=canvas.toDataURL("image/jpeg",0.68);
                canvas.width=0;
                canvas.height=0;
                clearTimeout(timer);
                finish({
                    poster:dataUrl,
                    width:w,
                    height:h,
                    contentAspect:detected.aspect,
                    isCropped:detected.cropped,
                    duration:dur
                });
              }catch(e) {
                clearTimeout(timer);
                finish({
                    poster:"",
                    width:tempVid.videoWidth||0,
                    height:tempVid.videoHeight||0,
                    contentAspect:0,
                    isCropped:false,
                    duration:Number.isFinite(tempVid.duration)?tempVid.duration:0
                });
              }
            };

            tempVid.onerror=()=>{
              clearTimeout(timer);
              finish({poster:"",width:0,height:0,contentAspect:0,isCropped:false,duration:0});
            };
        });
      }

      function getMediaPlayableUrl(item,isVideo=false,forceRebuild=false) {
        if (!isVideo&&item.dataUrl&&item.dataUrl.startsWith("data:")) {
          return item.dataUrl;
        }
        if (forceRebuild&&item.url) {
          try{URL.revokeObjectURL(item.url);}catch(e){}
          item.url="";
        }
        if (item.url)return item.url;
        if (item.blob instanceof Blob) {
          const mime=isVideo
          ?guessVideoMimeType(item.fileName,item.mimeType||item.blob.type)
          :guessMediaMimeType(item.fileName,item.mimeType||item.blob.type);
          const typedBlob=item.blob.type===mime?item.blob:item.blob.slice(0,item.blob.size,mime);
          item.blob=typedBlob;
          item.url=URL.createObjectURL(typedBlob);
          return item.url;
        }
        if (item.buffer) {
          const mime=isVideo
          ?guessVideoMimeType(item.fileName,item.mimeType)
          :guessMediaMimeType(item.fileName,item.mimeType);
          item.blob=new Blob([item.buffer],{type:mime});
          item.url=URL.createObjectURL(item.blob);
          return item.url;
        }
        return"";
      }

      function syncSequentialVideoTitles(persist=true) {
        const total=state.videos.length;
        state.videos.forEach((vid,idx)=>{
            if (!vid.customNamed) {
              vid.title="Video "+(total-idx);
            }
        });
        const cur=state.videos[state.currentVideoIndex];
        if (cur) {
          vidNowTitle.textContent=cur.title;
        }
        if (persist) {
          dbSyncAllVideosMeta();
        }
      }

      async function dbSyncAllVideosMeta() {
        try{
          const db=await openMusicDB();
          const tx=db.transaction(STORE_VIDEOS,"readwrite");
          const store=tx.objectStore(STORE_VIDEOS);
          state.videos.forEach((vid,idx)=>{
              const req=store.get(vid.id);
              req.onsuccess=()=>{
                const rec=req.result;
                if (rec) {
                  rec.order=idx;
                  rec.title=vid.title;
                  rec.customNamed=!!vid.customNamed;
                  rec.width=vid.width||rec.width||0;
                  rec.height=vid.height||rec.height||0;
                  rec.contentAspect=vid.contentAspect||rec.contentAspect||0;
                  rec.isCropped=!!vid.isCropped;
                  rec.duration=vid.duration||rec.duration||0;
                  store.put(rec);
                }
              };
          });
        }catch(e){}
      }

      async function dbSaveVideo(item,saveBinary=true) {
        try{
          const sourceBlob=item.blob instanceof Blob?item.blob:null;
          const mime=guessVideoMimeType(item.fileName,item.mimeType);

          let chunkCount=item.chunkCount||0;
          if (saveBinary&&sourceBlob) {
            chunkCount=await writeBlobInChunks("vid",item.id,sourceBlob);
            item.chunkCount=chunkCount;
          }

          const record={
            id:item.id,
            order:state.videos.findIndex(v=>v.id===item.id),
            title:item.title,
            customNamed:!!item.customNamed,
            size:item.size||(sourceBlob?sourceBlob.size:0),
            duration:item.duration||0,
            width:item.width||0,
            height:item.height||0,
            contentAspect:item.contentAspect||0,
            isCropped:!!item.isCropped,
            fileName:item.fileName||("video_"+item.id+".mp4"),
            mimeType:mime,
            poster:item.poster||"",
            chunkCount:chunkCount
          };

          const db=await openMusicDB();
          await new Promise((resolve,reject)=>{
              const tx=db.transaction(STORE_VIDEOS,"readwrite");
              tx.objectStore(STORE_VIDEOS).put(record);
              tx.oncomplete=()=>resolve();
              tx.onerror=()=>reject(tx.error||new Error("TxError"));
          });
          return true;
        }catch(err) {
          return false;
        }
      }

      async function dbSaveVideoMeta() {
        try{
          const db=await openMusicDB();
          const tx=db.transaction(STORE_VIDEO_META,"readwrite");
          tx.objectStore(STORE_VIDEO_META).put({
              key:"video_player_state",
              currentVideoId:state.videos[state.currentVideoIndex]?.id||null,
              nextVideoId:state.nextVideoId
          });
        }catch(e){}
      }

      async function dbDeleteVideo(vid) {
        await deleteBlobChunks("vid",vid.id,vid.chunkCount);
        try{
          const db=await openMusicDB();
          await new Promise(resolve=>{
              const tx=db.transaction(STORE_VIDEOS,"readwrite");
              tx.objectStore(STORE_VIDEOS).delete(vid.id);
              tx.oncomplete=()=>resolve();
              tx.onerror=()=>resolve();
          });
        }catch(e){}
      }

      async function restoreSavedVideos() {
        requestPersistentStorage();
        try{
          const db=await openMusicDB();
          const records=await new Promise((resolve,reject)=>{
              const tx=db.transaction(STORE_VIDEOS,"readonly");
              const req=tx.objectStore(STORE_VIDEOS).getAll();
              req.onsuccess=()=>resolve(req.result||[]);
              req.onerror=()=>reject(req.error);
          });

          const savedMeta=await new Promise(resolve=>{
              const tx=db.transaction(STORE_VIDEO_META,"readonly");
              const req=tx.objectStore(STORE_VIDEO_META).get("video_player_state");
              req.onsuccess=()=>resolve(req.result||null);
              req.onerror=()=>resolve(null);
          });

          if (!records.length)return;
          records.sort((a,b)=>(a.order??-a.id)-(b.order??-b.id));

          let maxId=0;
          for (const rec of records) {
            const mime=guessVideoMimeType(rec.fileName,rec.mimeType);
            let blob=null;
            if (rec.chunkCount>0) {
              blob=await readBlobFromChunks("vid",rec.id,rec.chunkCount,mime);
            }else if(rec.blob instanceof Blob) {
              blob=rec.blob.type===mime?rec.blob:rec.blob.slice(0,rec.blob.size,mime);
            }else if(rec.buffer) {
              blob=new Blob([rec.buffer],{type:mime});
            }
            if (!blob||blob.size===0)continue;

            const url=URL.createObjectURL(blob);
            if (rec.id>maxId)maxId=rec.id;

            let poster=rec.poster||"";
            let width=rec.width||0;
            let height=rec.height||0;
            let contentAspect=rec.contentAspect||0;
            let isCropped=!!rec.isCropped;
            let duration=rec.duration||0;

            if (!poster||!width||!height||!contentAspect) {
              const probed=await probeVideoAsset(url);
              if (!poster)poster=probed.poster;
              if (!width)width=probed.width;
              if (!height)height=probed.height;
              if (!contentAspect) {
                contentAspect=probed.contentAspect;
                isCropped=probed.isCropped;
              }
              if (!duration)duration=probed.duration;
            }

            const item={
              id:rec.id,
              title:rec.title||("Video "+rec.id),
              customNamed:!!rec.customNamed,
              size:rec.size||blob.size||0,
              duration,
              width,
              height,
              contentAspect,
              isCropped,
              fileName:rec.fileName||("video_"+rec.id+".mp4"),
              mimeType:mime,
              poster,
              chunkCount:rec.chunkCount||0,
              blob,
              url
            };
            state.videos.push(item);

            if ((!rec.poster&&poster)||(!rec.contentAspect&&contentAspect)) {
              dbSaveVideo(item,false);
            }
          }

          state.nextVideoId=Math.max(maxId+1,savedMeta?.nextVideoId||1);
          syncSequentialVideoTitles(true);
          renderVideoList();
          updateCornerSwitchUI();

          if (state.videos.length) {
            let restoreIdx=0;
            if (savedMeta?.currentVideoId) {
              const found=state.videos.findIndex(v=>v.id===savedMeta.currentVideoId);
              if (found>=0)restoreIdx=found;
            }
            preloadVideoAtIndex(restoreIdx);
          }
        }catch(e){}
      }

      function preloadVideoAtIndex(index,forceRebuild=false,seekTime=0) {
        if (index<0||index>=state.videos.length)return;
        state.currentVideoIndex=index;
        const vid=state.videos[index];
        const url=getMediaPlayableUrl(vid,true,forceRebuild);
        if (!url)return;

        vidPlaceholder.hidden=true;
        videoPlayer.hidden=false;
        applyVideoAspectLayout(vid.width,vid.height,vid.contentAspect,vid.isCropped);

        if (vid.poster) {
          videoPlayer.setAttribute("poster",vid.poster);
        }else{
          videoPlayer.removeAttribute("poster");
        }
        videoPlayer.src=url;
        videoPlayer.load();

        if (seekTime>0) {
          videoPlayer.addEventListener("loadedmetadata",()=>{
              try{videoPlayer.currentTime=Math.min(seekTime,videoPlayer.duration||seekTime);}catch(e){}
            },{once:true});
        }

        vidNowTitle.textContent=vid.title;
        vidNowSub.textContent=fmtBytes(vid.size)+(vid.duration?" • "+fmt(vid.duration):"");
        renderVideoList();
      }

      async function dbSaveTrack(track,saveBinary=true) {
        try{
          const sourceBlob=track.blob instanceof Blob?track.blob:null;
          const mimeType=guessMediaMimeType(track.fileName,track.mimeType);

          let chunkCount=track.chunkCount||0;
          if (saveBinary&&sourceBlob) {
            if (chunkCount>0) {
              await deleteBlobChunks("trk",track.id,chunkCount);
            }
            chunkCount=await writeBlobInChunks("trk",track.id,sourceBlob);
            track.chunkCount=chunkCount;
          }

          const db=await openMusicDB();
          await new Promise((resolve,reject)=>{
              const tx=db.transaction(STORE_TRACKS,"readwrite");
              tx.objectStore(STORE_TRACKS).put({
                  id:track.id,
                  order:state.playlist.findIndex(t=>t.id===track.id),
                  title:track.title,
                  artist:cleanSubtitle(track.artist),
                  duration:track.duration||0,
                  fromVideo:!!track.fromVideo,
                  customNamed:!!track.customNamed,
                  chunkCount:chunkCount,
                  fileName:track.fileName||("track_"+track.id+".wav"),
                  fileType:mimeType
              });
              tx.oncomplete=()=>resolve();
              tx.onerror=()=>reject(tx.error);
          });
        }catch(e){}
      }

      async function dbSyncAllOrdersAndTitles() {
        try{
          const db=await openMusicDB();
          const tx=db.transaction(STORE_TRACKS,"readwrite");
          const store=tx.objectStore(STORE_TRACKS);
          state.playlist.forEach((track,idx)=>{
              const getReq=store.get(track.id);
              getReq.onsuccess=()=>{
                const rec=getReq.result;
                if (rec) {
                  rec.order=idx;
                  rec.title=track.title;
                  rec.artist=cleanSubtitle(track.artist);
                  rec.duration=track.duration||rec.duration||0;
                  rec.customNamed=!!track.customNamed;
                  store.put(rec);
                }
              };
          });
        }catch(e){}
      }

      async function dbDeleteTrack(track) {
        await deleteBlobChunks("trk",track.id,track.chunkCount);
        try{
          const db=await openMusicDB();
          const tx=db.transaction(STORE_TRACKS,"readwrite");
          tx.objectStore(STORE_TRACKS).delete(track.id);
        }catch(e){}
      }

      async function dbSaveAppState() {
        try{
          const db=await openMusicDB();
          const tx=db.transaction(STORE_META,"readwrite");
          tx.objectStore(STORE_META).put({
              key:"player_state",
              currentId:state.playlist[state.currentIndex]?.id||null,
              shuffle:state.shuffle,
              repeat:state.repeat,
              volume:state.volume,
              nextId:state.nextId
          });
        }catch(e){}
      }

      async function restoreSavedLibrary() {
        requestPersistentStorage();
        try{
          const db=await openMusicDB();
          const records=await new Promise((resolve,reject)=>{
              const tx=db.transaction(STORE_TRACKS,"readonly");
              const req=tx.objectStore(STORE_TRACKS).getAll();
              req.onsuccess=()=>resolve(req.result||[]);
              req.onerror=()=>reject(req.error);
          });

          const savedMeta=await new Promise(resolve=>{
              const tx=db.transaction(STORE_META,"readonly");
              const req=tx.objectStore(STORE_META).get("player_state");
              req.onsuccess=()=>resolve(req.result||null);
              req.onerror=()=>resolve(null);
          });

          if (savedMeta) {
            state.shuffle=!!savedMeta.shuffle;
            state.repeat=Number.isInteger(savedMeta.repeat)?savedMeta.repeat:0;
            if (Number.isFinite(savedMeta.volume)) {
              state.volume=savedMeta.volume;
              audio.volume=state.volume;
            }
            $("#shuffleBtn").classList.toggle("active",state.shuffle);
            $("#repeatBtn").classList.toggle("active",state.repeat>0);
          }

          if (!records.length)return;

          records.sort((a,b)=>(a.order??a.id)-(b.order??b.id));

          let maxId=0;
          for (let idx=0;idx<records.length;idx++) {
            const rec=records[idx];
            const mime=guessMediaMimeType(rec.fileName,rec.fileType);
            let blob=null;

            if (rec.chunkCount>0) {
              blob=await readBlobFromChunks("trk",rec.id,rec.chunkCount,mime);
            }else if(rec.blob instanceof Blob) {
              blob=rec.blob;
            }else if(rec.buffer) {
              blob=new Blob([rec.buffer],{type:mime});
            }
            if (!blob)continue;

            let finalBlob=blob;
            let finalMime=mime;
            let finalFileName=rec.fileName||("track_"+rec.id+".wav");
            let finalDuration=rec.duration||0;
            let needsUpgrade=false;

            if (finalMime.startsWith("video/")) {
              const converted=await extractPureAudioFromMediaBlob(blob,finalFileName,finalMime);
              if (converted.mimeType.startsWith("audio/")) {
                finalBlob=converted.blob;
                finalMime=converted.mimeType;
                finalFileName=converted.fileName;
                if (converted.duration>0)finalDuration=converted.duration;
                needsUpgrade=true;
              }
            }

            if (rec.id>maxId)maxId=rec.id;

            const item={
              id:rec.id,
              url:"",
              dataUrl:"",
              blob:finalBlob,
              chunkCount:rec.chunkCount||0,
              fileName:finalFileName,
              mimeType:finalMime,
              title:rec.customNamed?rec.title:("Bản nhạc "+(state.playlist.length+1)),
              artist:cleanSubtitle(rec.artist),
              duration:finalDuration,
              objectURL:false,
              fromVideo:!!rec.fromVideo,
              customNamed:!!rec.customNamed
            };
            await ensurePersistentAudioSrc(item);
            state.playlist.push(item);

            if (needsUpgrade) {
              dbSaveTrack(item,true);
            }
          }

          state.nextId=Math.max(maxId+1,savedMeta?.nextId||1);
          renderPlaylist();
          updateCornerSwitchUI();

          if (state.playlist.length) {
            let restoreIdx=0;
            if (savedMeta?.currentId) {
              const found=state.playlist.findIndex(t=>t.id===savedMeta.currentId);
              if (found>=0)restoreIdx=found;
            }
            await preloadTrackAtIndex(restoreIdx);
          }
        }catch(e){}
      }

      async function preloadTrackAtIndex(index) {
        if (index<0||index>=state.playlist.length)return;
        state.currentIndex=index;
        const track=state.playlist[index];

        const persistentUrl=await ensurePersistentAudioSrc(track);
        if (persistentUrl) {
          audio.src=persistentUrl;
        }

        npTitle.textContent=track.title;
        npArtist.textContent=cleanSubtitle(track.artist);
        identifyBtn.hidden=!track.blob;
        identifyBtn.classList.remove("scanning");
        identifyLabel.textContent=track.customNamed?"Nhận diện lại":"Nhận diện tên bài";
        if (track.duration) {
          durTime.textContent=fmt(track.duration);
        }

        renderPlaylist();
        updateMediaSession(track);
        updatePlayUI();
      }

      function toast(message,type="info",duration=2400) {
        const el=document.createElement("div");
        el.className="toast "+type;
        el.textContent=message;
        toastWrap.append(el);
        setTimeout(()=>el.remove(),duration);
      }

      function fmt(value) {
        if (!Number.isFinite(value)||value<0)return"0:00";
        const m=Math.floor(value/60);
        const s=Math.floor(value%60);
        return m+":"+(s<10?"0":"")+s;
      }

      function fmtBytes(bytes) {
        if (!bytes)return"";
        if (bytes<1024*1024)return(bytes/1024).toFixed(0)+" KB";
        return(bytes/(1024*1024)).toFixed(1)+" MB";
      }

      function esc(value) {
        return String(value).replace(/[&<>"']/g,c=>({
            "&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"
          }[c]));
      }

      function syncSequentialTitles() {
        state.playlist.forEach((track,idx)=>{
            if (!track.customNamed) {
              track.title="Bản nhạc "+(idx+1);
            }
        });
        const cur=state.playlist[state.currentIndex];
        if (cur) {
          npTitle.textContent=cur.title;
          updateMediaSession(cur);
        }
        dbSyncAllOrdersAndTitles();
      }

      async function captureAudioSampleWav(track) {
        const AudioCtx=window.OfflineAudioContext||window.webkitOfflineAudioContext;
        if (!AudioCtx||!track.blob)return null;

        const maxBytes=Math.min(track.blob.size,2*1024*1024);
        const arrayBuf=await track.blob.slice(0,maxBytes).arrayBuffer();

        const tempCtx=new (window.AudioContext||window.webkitAudioContext)();
        let decoded;
        try{
          decoded=await tempCtx.decodeAudioData(arrayBuf);
        }finally{
          tempCtx.close().catch(()=>{});
        }

        const targetRate=16000;
        const duration=Math.min(decoded.duration,7);
        if (duration<1.2)return null;

        const offline=new AudioCtx(1,Math.floor(duration*targetRate),targetRate);
        const src=offline.createBufferSource();
        src.buffer=decoded;
        src.connect(offline.destination);
        src.start(0,0,duration);

        const rendered=await offline.startRendering();
        const samples=rendered.getChannelData(0);

        const wavBuffer=new ArrayBuffer(44+samples.length*2);
        const view=new DataView(wavBuffer);
        const writeStr=(offset,s)=>{for(let i=0;i<s.length;i++)view.setUint8(offset+i,s.charCodeAt(i));};

        writeStr(0,"RIFF");
        view.setUint32(4,36+samples.length*2,true);
        writeStr(8,"WAVE");
        view.setUint16(12,0x666d,false);
        view.setUint16(14,0x7420,false);
        view.setUint32(16,16,true);
        view.setUint16(20,1,true);
        view.setUint16(22,1,true);
        view.setUint32(24,targetRate,true);
        view.setUint32(28,targetRate*2,true);
        view.setUint16(32,2,true);
        view.setUint16(34,16,true);
        writeStr(36,"data");
        view.setUint32(40,samples.length*2,true);

        let offset=44;
        for (let i=0;i<samples.length;i++,offset+=2) {
          const s=Math.max(-1,Math.min(1,samples[i]));
          view.setInt16(offset,s<0?s*0x8000:s*0x7FFF,true);
        }

        return new Blob([wavBuffer],{type:"audio/wav"});
      }

      async function recognizeTrackAudio(track,silent=false) {
        if (!track||!track.blob)return false;

        if (track.id===state.playlist[state.currentIndex]?.id) {
          identifyBtn.classList.add("scanning");
          identifyLabel.textContent="Đang nghe nhận diện...";
        }

        try{
          const wavBlob=await captureAudioSampleWav(track);
          if (!wavBlob)throw new Error("Không trích được mẫu âm thanh");

          const form=new FormData();
          form.append("api_token",state.auddToken);
          form.append("file",wavBlob,"sample.wav");
          form.append("return","apple_music,spotify");

          const res=await fetch("https://api.audd.io/",{method:"POST",body:form});
          const json=await res.json();

          if (json&&json.status==="success"&&json.result&&json.result.title) {
            track.title=json.result.title;
            track.artist=cleanSubtitle(json.result.artist);
            track.customNamed=true;

            if (state.playlist[state.currentIndex]?.id===track.id) {
              npTitle.textContent=track.title;
              npArtist.textContent=track.artist;
              updateMediaSession(track);
            }
            renderPlaylist();
            dbSaveTrack(track,false);
            if (!silent)toast("Đã nhận diện: "+track.title,"ok",3200);
            return true;
          }else if(json&&json.error&&json.error.error_code===901) {
            if (!silent) {
              const userKey=prompt(
                "Lượt nhận diện miễn phí hôm nay đã hết.\nNhập API Token miễn phí từ audd.io (hoặc bấm Hủy để tự đặt tên):",
                ""
              );
              if (userKey&&userKey.trim()) {
                state.auddToken=userKey.trim();
                localStorage.setItem("audd_api_token",state.auddToken);
                return recognizeTrackAudio(track,false);
              }
            }
          }else{
            if (!silent)toast("Không khớp giai điệu trên kho nhạc. Bạn có thể bấm biểu tượng bút để tự đặt tên.","info",3200);
          }
        }catch(err) {
          if (!silent)toast("Chưa nhận diện được tự động, bạn có thể bấm nút bút để đặt tên.","info",2800);
        }finally{
          if (track.id===state.playlist[state.currentIndex]?.id) {
            identifyBtn.classList.remove("scanning");
            identifyLabel.textContent=track.customNamed?"Nhận diện lại":"Nhận diện tên bài";
          }
        }
        return false;
      }

      function renameTrackPrompt(track) {
        const newTitle=prompt("Tên bài hát:",track.title);
        if (newTitle===null)return;
        const trimmedTitle=newTitle.trim();
        if (!trimmedTitle)return;

        track.title=trimmedTitle;
        track.customNamed=true;

        if (state.playlist[state.currentIndex]?.id===track.id) {
          npTitle.textContent=track.title;
          updateMediaSession(track);
        }
        renderPlaylist();
        dbSaveTrack(track,false);
        toast("Đã cập nhật và lưu tên bài hát.","ok");
      }

      function renderPlaylist() {
        const isEmpty=state.playlist.length===0;
        emptyEl.hidden=!isEmpty;
        playlistEl.hidden=isEmpty;
        listCount.textContent=state.playlist.length+" bài";
        playlistEl.innerHTML="";
        updateCornerSwitchUI();

        state.playlist.forEach((track,index)=>{
            const row=document.createElement("div");
            const isSelected=index===state.currentIndex;
            row.className="track"+(isSelected?" playing":"")+(isSelected&&state.isPlaying?" is-live":"");
            const subtitle=cleanSubtitle(track.artist);

            row.innerHTML=`
               <div class="t-ico">
                <svg viewBox="0 0 24 24">
                 <path d="M9 18V5l12-2v13"/>
                 <circle cx="6" cy="18" r="3"/>
                 <circle cx="18" cy="16" r="3"/>
                </svg>
               </div>
               <div class="t-info">
                <div class="t-title">${esc(track.title)}</div>
                <div class="t-artist">${esc(subtitle)}</div>
               </div>
               <div class="t-dur">${track.duration?fmt(track.duration):"—"}</div>
               <button class="t-act t-edit" type="button" aria-label="Sửa tên">✎</button>
               <button class="t-act t-del" type="button" aria-label="Xóa bài">×</button>
              `;

            row.addEventListener("click",e=>{
                if (e.target.closest(".t-act"))return;
                playIndex(index);
            });

            row.querySelector(".t-edit").addEventListener("click",e=>{
                e.stopPropagation();
                renameTrackPrompt(track);
            });

            row.querySelector(".t-del").addEventListener("click",e=>{
                e.stopPropagation();
                removeTrack(track.id);
            });

            playlistEl.append(row);
        });
      }

      function openVideoMenu(index) {
        if (index<0||index>=state.videos.length)return;
        state.menuVideoIndex=index;
        const vid=state.videos[index];
        vidSheetTitle.textContent=vid.title;
        vidSheetSub.textContent=fmtBytes(vid.size)+(vid.duration?" • "+fmt(vid.duration):"");
        vidActionBackdrop.hidden=false;
      }

      function closeVideoMenu() {
        vidActionBackdrop.hidden=true;
        state.menuVideoIndex=-1;
      }

      vidActionBackdrop.addEventListener("click",e=>{
          if (e.target===vidActionBackdrop)closeVideoMenu();
      });

      $("#vidCancelAction").addEventListener("click",closeVideoMenu);

      $("#vidRenameAction").addEventListener("click",async()=>{
          const idx=state.menuVideoIndex;
          closeVideoMenu();
          if (idx<0||idx>=state.videos.length)return;
          const vid=state.videos[idx];

          const newTitle=prompt("Nhập tên mới cho video:",vid.title);
          if (newTitle===null)return;
          const trimmed=newTitle.trim();
          if (!trimmed)return;

          vid.title=trimmed;
          vid.customNamed=true;
          if (state.currentVideoIndex===idx) {
            vidNowTitle.textContent=vid.title;
          }
          renderVideoList();
          await dbSaveVideo(vid,false);
          toast("Đã đổi tên video.","ok");
      });

      $("#vidDeleteAction").addEventListener("click",async()=>{
          const idx=state.menuVideoIndex;
          closeVideoMenu();
          if (idx<0||idx>=state.videos.length)return;
          const vid=state.videos[idx];

          const ok=confirm(`Xóa "${vid.title}" khỏi album?`);
          if (!ok)return;

          await removeVideoAtIndex(idx);
          toast("Đã xóa video khỏi album.","ok");
      });

      function renderVideoList() {
        const hasVideos=state.videos.length>0;
        videoEmptyEl.hidden=hasVideos;
        videoListEl.hidden=!hasVideos;
        vidCount.textContent=state.videos.length+" video";
        videoListEl.innerHTML="";
        updateCornerSwitchUI();

        state.videos.forEach((vid,index)=>{
            const cell=document.createElement("div");
            cell.className="album-cell"+(index===state.currentVideoIndex?" playing":"");
            cell.title=vid.title;

            const mediaPreview=vid.poster
            ?`<img class="album-poster" src="${vid.poster}" alt="${esc(vid.title)}" loading="lazy">`
            :`<div class="album-fallback"><svg viewBox="0 0 24 24"><rect x="3" y="5" width="14" height="14" rx="2"/><path d="m17 10 4-3v10l-4-3z"/></svg></div>`;

            cell.innerHTML=`
               ${mediaPreview}
               <div class="album-shade"></div>
               <div class="album-tag">${esc(vid.title)}</div>
               <button class="album-more" type="button" aria-label="Tùy chọn video">⋯</button>
               <div class="album-foot">
                <div class="album-play-dot"><svg viewBox="0 0 24 24"><path d="M8 5v14l11-7z"/></svg></div>
                <span class="album-dur">${vid.duration?fmt(vid.duration):fmtBytes(vid.size)}</span>
               </div>
              `;

            cell.addEventListener("click",e=>{
                if (e.target.closest(".album-more"))return;
                playVideoAtIndex(index);
            });

            cell.querySelector(".album-more").addEventListener("click",e=>{
                e.stopPropagation();
                openVideoMenu(index);
            });

            videoListEl.append(cell);
        });
      }

      let videoRetryDone=false;
      function playVideoAtIndex(index,forceRebuild=false) {
        if (index<0||index>=state.videos.length)return;

        if (!audio.paused) {
          state.userPaused=true;
          stopKeepAlivePulse();
          audio.pause();
          updatePlayUI();
          updatePlaybackState("paused");
        }

        videoRetryDone=forceRebuild;
        state.currentVideoIndex=index;
        const vid=state.videos[index];
        const url=getMediaPlayableUrl(vid,true,forceRebuild);

        vidPlaceholder.hidden=true;
        videoPlayer.hidden=false;
        applyVideoAspectLayout(vid.width,vid.height,vid.contentAspect,vid.isCropped);

        if (vid.poster) {
          videoPlayer.setAttribute("poster",vid.poster);
        }else{
          videoPlayer.removeAttribute("poster");
        }
        videoPlayer.src=url;
        videoPlayer.load();

        vidNowTitle.textContent=vid.title;
        vidNowSub.textContent=fmtBytes(vid.size)+(vid.duration?" • "+fmt(vid.duration):"");

        renderVideoList();
        dbSaveVideoMeta();
        videoPlayer.play().catch(()=>{});
      }

      videoPlayer.addEventListener("play",()=>{
          if (!vidAmbientCanvas.hidden) {
            drawAmbientFrame();
            startAmbientLoop();
          }
      });

      videoPlayer.addEventListener("pause",()=>{
          stopAmbientLoop();
          drawAmbientFrame();
      });

      videoPlayer.addEventListener("ended",()=>{
          stopAmbientLoop();
      });

      videoPlayer.addEventListener("seeked",()=>{
          drawAmbientFrame();
      });

      videoPlayer.addEventListener("loadedmetadata",()=>{
          const vid=state.videos[state.currentVideoIndex];
          if (videoPlayer.videoWidth>0&&videoPlayer.videoHeight>0) {
            if (vid) {
              vid.width=videoPlayer.videoWidth;
              vid.height=videoPlayer.videoHeight;
            }
            applyVideoAspectLayout(videoPlayer.videoWidth,videoPlayer.videoHeight,vid?.contentAspect||0,!!vid?.isCropped);
          }
          if (vid&&Number.isFinite(videoPlayer.duration)) {
            vid.duration=videoPlayer.duration;
            vidNowSub.textContent=fmtBytes(vid.size)+" • "+fmt(vid.duration);
            renderVideoList();
            dbSaveVideo(vid,false);
          }
      });

      videoPlayer.addEventListener("loadeddata",()=>{
          const vid=state.videos[state.currentVideoIndex];
          if (videoPlayer.videoWidth>0&&videoPlayer.videoHeight>0) {
            if (vid&&!vid.contentAspect) {
              const detected=detectActiveContentAspect(videoPlayer,videoPlayer.videoWidth,videoPlayer.videoHeight);
              vid.contentAspect=detected.aspect;
              vid.isCropped=detected.cropped;
              dbSaveVideo(vid,false);
            }
            applyVideoAspectLayout(videoPlayer.videoWidth,videoPlayer.videoHeight,vid?.contentAspect||0,!!vid?.isCropped);
          }
          if (videoPlayer.paused&&videoPlayer.currentTime===0&&Number.isFinite(videoPlayer.duration)&&videoPlayer.duration>0.2) {
            try{videoPlayer.currentTime=0.05;}catch(e){}
          }
          drawAmbientFrame();
      });

      videoPlayer.addEventListener("error",()=>{
          if (state.currentVideoIndex>=0&&!videoRetryDone) {
            videoRetryDone=true;
            playVideoAtIndex(state.currentVideoIndex,true);
          }
      });

      async function removeVideoAtIndex(index) {
        if (index<0||index>=state.videos.length)return;
        const vid=state.videos[index];

        if (index===state.currentVideoIndex) {
          videoPlayer.pause();
          videoPlayer.removeAttribute("src");
          videoPlayer.removeAttribute("poster");
          videoPlayer.load();
          videoPlayer.hidden=true;
          vidPlaceholder.hidden=false;
          resetVideoStageLayout();
          vidNowTitle.textContent="Trình phát Video";
          vidNowSub.textContent="Chưa có video nào đang mở";
          state.currentVideoIndex=-1;
        }else if(index<state.currentVideoIndex) {
          state.currentVideoIndex--;
        }

        if (vid.url) {
          try{URL.revokeObjectURL(vid.url);}catch(e){}
        }
        vid.blob=null;
        state.videos.splice(index,1);
        await dbDeleteVideo(vid);

        if (state.videos.length) {
          syncSequentialVideoTitles(true);
        }
        await dbSaveVideoMeta();
        renderVideoList();
      }

      async function importWatchVideos(files) {
        const selected=Array.from(files||[]).filter(file=>
          file.type.startsWith("video/")||/\.(mp4|mov|m4v|webm|avi)$/i.test(file.name)
        );

        if (!selected.length) {
          toast("Vui lòng chọn tệp video hợp lệ.","err");
          return;
        }

        toast("Đang lưu vĩnh viễn "+selected.length+" video vào máy...","info",2200);

        let savedCount=0;
        for (const file of selected) {
          const mime=guessVideoMimeType(file.name,file.type);
          const rawBuffer=await file.arrayBuffer();
          const safeBlob=new Blob([rawBuffer],{type:mime});
          const url=URL.createObjectURL(safeBlob);
          const orderNumber=state.videos.length+1;
          const probed=await probeVideoAsset(url);

          const item={
            id:state.nextVideoId++,
            title:"Video "+orderNumber,
            customNamed:false,
            size:safeBlob.size||0,
            duration:probed.duration||0,
            width:probed.width||0,
            height:probed.height||0,
            contentAspect:probed.contentAspect||0,
            isCropped:!!probed.isCropped,
            fileName:file.name,
            mimeType:mime,
            poster:probed.poster||"",
            chunkCount:0,
            blob:safeBlob,
            url
          };

          state.videos.unshift(item);
          syncSequentialVideoTitles(false);
          renderVideoList();
          const ok=await dbSaveVideo(item,true);
          if (ok)savedCount++;
        }

        syncSequentialVideoTitles(true);
        await dbSaveVideoMeta();
        renderVideoList();
        playVideoAtIndex(0);
        if (savedCount>0) {
          toast("Đã lưu vĩnh viễn "+savedCount+" video vào album.","ok");
        }
      }

      $("#pickWatchVideoBtn").addEventListener("click",()=>{
          watchVideoInput.value="";
          watchVideoInput.click();
      });

      watchVideoInput.addEventListener("change",e=>{
          importWatchVideos(e.target.files);
      });

      async function importVideos(files) {
        const selected=Array.from(files||[]).filter(file=>
          file.type.startsWith("video/")||file.type.startsWith("audio/")||/\.(mp4|mov|m4v|mp3|m4a|wav|aac|ogg)$/i.test(file.name)
        );

        if (!selected.length) {
          toast("Không tìm thấy tệp âm thanh hoặc video hợp lệ.","err");
          return;
        }

        toast("Đang tách âm thanh chạy ngầm chuẩn từ "+selected.length+" tệp...","info",2200);
        const startPlayIdx=state.currentIndex===-1?state.playlist.length:-1;

        for (const file of selected) {
          const isVid=file.type.startsWith("video/")||/\.(mp4|mov|m4v|webm|avi|3gp)$/i.test(file.name);
          const extracted=await extractPureAudioFromMediaBlob(file,file.name,file.type);
          const orderNumber=state.playlist.length+1;

          const item={
            id:state.nextId++,
            url:"",
            dataUrl:"",
            blob:extracted.blob,
            chunkCount:0,
            fileName:extracted.fileName,
            mimeType:extracted.mimeType,
            title:"Bản nhạc "+orderNumber,
            artist:"",
            duration:extracted.duration||0,
            objectURL:false,
            fromVideo:isVid,
            customNamed:false
          };

          await ensurePersistentAudioSrc(item);
          state.playlist.push(item);
          renderPlaylist();
          await dbSaveTrack(item,true);
        }

        await dbSaveAppState();
        renderPlaylist();

        if (startPlayIdx>=0) {
          playIndex(startPlayIdx);
        }

        toast("Đã tách âm thanh & lưu vĩnh viễn "+selected.length+" bài.","ok",2500);
      }

      function removeTrack(id) {
        const index=state.playlist.findIndex(item=>item.id===id);
        if (index<0)return;

        const item=state.playlist[index];
        const wasCurrent=index===state.currentIndex;

        if (wasCurrent) {
          stopAudio();
          state.currentIndex=-1;
        }

        state.playlist.splice(index,1);
        dbDeleteTrack(item);

        if (index<state.currentIndex) {
          state.currentIndex--;
        }

        if (item.url) {
          try{URL.revokeObjectURL(item.url);}catch(e){}
        }
        item.dataUrl="";
        item.blob=null;

        if (!state.playlist.length) {
          state.currentIndex=-1;
          stopAudio();
        }else{
          syncSequentialTitles();
        }

        dbSaveAppState();
        renderPlaylist();
      }

      function stopAudio() {
        playAttemptToken++;
        state.userPaused=true;
        state.lastKnownTime=0;
        stopKeepAlivePulse();
        try{
          audio.pause();
          audio.removeAttribute("src");
          audio.load();
        }catch(e){}

        state.isPlaying=false;
        stopAudioReactiveLoop();
        updatePlayUI();
        updatePlaybackState("none");

        npTitle.textContent="Chưa phát bài nào";
        npArtist.textContent="Nhấn Tách Video để chọn nhạc";
        identifyBtn.hidden=true;

        seekFill.style.width="0%";
        curTime.textContent="0:00";
        durTime.textContent="0:00";
      }

      function playIndex(index) {
        if (index<0||index>=state.playlist.length)return;

        if (!videoPlayer.paused) {
          videoPlayer.pause();
        }

        claimOSPlaybackSession();
        ensureHardwareAudioKeepAlive();
        const token=++playAttemptToken;
        state.userPaused=false;
        state.lastKnownTime=0;
        state.currentIndex=index;
        const track=state.playlist[index];

        npTitle.textContent=track.title;
        npArtist.textContent=cleanSubtitle(track.artist);
        identifyBtn.hidden=!track.blob;
        identifyBtn.classList.remove("scanning");
        identifyLabel.textContent=track.customNamed?"Nhận diện lại":"Nhận diện tên bài";

        renderPlaylist();
        updateMediaSession(track);
        dbSaveAppState();
        startKeepAlivePulse();

        const startSrc=track.dataUrl||getMediaPlayableUrl(track,false);
        audio.volume=state.volume;
        if (startSrc&&audio.src!==startSrc) {
          audio.src=startSrc;
        }

        const playPromise=audio.play();
        if (playPromise!==undefined) {
          playPromise.then(()=>{
              if (token!==playAttemptToken)return;
              state.isPlaying=true;
              updatePlayUI();
              updatePlaybackState("playing");
              if (!track.dataUrl) {
                ensurePersistentAudioSrc(track).catch(()=>{});
              }
          }).catch(err=>{
              if (token!==playAttemptToken)return;
              state.isPlaying=false;
              updatePlayUI();
              updatePlaybackState("paused");
              if (err&&err.name==="NotAllowedError") {
                toast("Chạm nút Phát để bắt đầu nghe.","info",2800);
              }
          });
        }
      }

      function updatePlayUI() {
        state.isPlaying=!audio.paused&&!audio.ended;

        playIcon.innerHTML=state.isPlaying
        ?'<path d="M6 4h4v16H6zM14 4h4v16h-4z"/>'
        :'<path d="M8 5v14l11-7z"/>';

        waveBox.classList.toggle("active",state.isPlaying);
        nowCard.classList.toggle("playing",state.isPlaying);

        const rows=playlistEl.querySelectorAll(".track");
        rows.forEach((row,idx)=>{
            const isSelected=idx===state.currentIndex;
            row.classList.toggle("playing",isSelected);
            row.classList.toggle("is-live",isSelected&&state.isPlaying);
            if (!isSelected||!state.isPlaying) {
              row.style.setProperty("--audio-pulse","0");
            }
        });

        if (state.isPlaying&&!document.hidden) {
          startAudioReactiveLoop();
        }
      }

      function togglePlay() {
        if (state.currentIndex<0) {
          if (state.playlist.length)playIndex(0);
          else toast("Danh sách đang trống.","info");
          return;
        }

        if (audio.paused) {
          if (!videoPlayer.paused)videoPlayer.pause();
          claimOSPlaybackSession();
          ensureHardwareAudioKeepAlive();
          state.userPaused=false;
          startKeepAlivePulse();
          if (!audio.src||audio.error) {
            playIndex(state.currentIndex);
            return;
          }
          const token=++playAttemptToken;
          audio.play().then(()=>{
              if (token!==playAttemptToken)return;
              state.isPlaying=true;
              updatePlayUI();
              updatePlaybackState("playing");
          }).catch(()=>{
              playIndex(state.currentIndex);
          });
        }else{
          state.userPaused=true;
          stopKeepAlivePulse();
          audio.pause();
          updatePlayUI();
          updatePlaybackState("paused");
        }
      }

      function nextTrack(auto=false) {
        if (!state.playlist.length)return;

        if (state.repeat===2&&auto) {
          state.userPaused=false;
          state.lastKnownTime=0;
          audio.currentTime=0;
          startKeepAlivePulse();
          audio.play().then(()=>updatePlaybackState("playing")).catch(()=>{});
          return;
        }

        let next;

        if (state.shuffle) {
          next=Math.floor(Math.random()*state.playlist.length);
          if (state.playlist.length>1&&next===state.currentIndex) {
            next=(next+1)%state.playlist.length;
          }
        }else{
          next=state.currentIndex+1;
          if (next>=state.playlist.length) {
            if (state.repeat===1||auto) {
              next=0;
            }else{
              state.userPaused=true;
              stopKeepAlivePulse();
              audio.pause();
              updatePlayUI();
              updatePlaybackState("paused");
              return;
            }
          }
        }

        playIndex(next);
      }

      function prevTrack() {
        if (!state.playlist.length)return;

        if (audio.currentTime>3) {
          audio.currentTime=0;
          syncPositionState();
          return;
        }

        let prev=state.currentIndex-1;

        if (state.shuffle) {
          prev=Math.floor(Math.random()*state.playlist.length);
          if (state.playlist.length>1&&prev===state.currentIndex) {
            prev=(prev+1)%state.playlist.length;
          }
        }

        if (prev<0)prev=state.playlist.length-1;

        playIndex(prev);
      }

      audio.addEventListener("timeupdate",()=>{
          if (!Number.isFinite(audio.duration))return;
          state.lastKnownTime=audio.currentTime||0;
          if (!document.hidden) {
            seekFill.style.width=(audio.currentTime/audio.duration*100)+"%";
            curTime.textContent=fmt(audio.currentTime);
          }
      });

      audio.addEventListener("loadedmetadata",()=>{
          durTime.textContent=fmt(audio.duration);

          const item=state.playlist[state.currentIndex];
          if (item&&Number.isFinite(audio.duration)&&audio.duration>0) {
            item.duration=audio.duration;
            renderPlaylist();
            dbSaveTrack(item,false);
          }
          syncPositionState();
      });

      audio.addEventListener("durationchange",syncPositionState);
      audio.addEventListener("ratechange",syncPositionState);
      audio.addEventListener("seeked",syncPositionState);

      audio.addEventListener("play",()=>{
          state.isPlaying=true;
          state.userPaused=false;
          startKeepAlivePulse();
          updatePlayUI();
          updatePlaybackState("playing");
          syncPositionState();
      });

      audio.addEventListener("pause",()=>{
          if (!state.userPaused&&!audio.ended&&state.currentIndex>=0) {
            scheduleInterruptionRecovery();
            return;
          }
          state.isPlaying=false;
          stopKeepAlivePulse();
          updatePlayUI();
          updatePlaybackState("paused");
          syncPositionState();
      });

      audio.addEventListener("stalled",()=>{
          if (!state.userPaused&&state.currentIndex>=0) {
            scheduleInterruptionRecovery();
          }
      });

      audio.addEventListener("suspend",()=>{
          if (!state.userPaused&&state.currentIndex>=0&&audio.paused) {
            scheduleInterruptionRecovery();
          }
      });

      audio.addEventListener("ended",()=>nextTrack(true));

      audio.addEventListener("error",()=>{
          if (!audio.currentSrc||document.hidden)return;
          toast("Tệp này không có âm thanh hoặc định dạng không hỗ trợ.","err",3000);
      });

      seek.addEventListener("click",event=>{
          if (!Number.isFinite(audio.duration))return;

          const rect=seek.getBoundingClientRect();
          audio.currentTime=Math.max(
            0,
            Math.min(1,(event.clientX-rect.left)/rect.width)
          )*audio.duration;
          state.lastKnownTime=audio.currentTime;
          syncPositionState();
      });

      function updatePlaybackState(status) {
        if ("mediaSession"in navigator) {
          try{
            navigator.mediaSession.playbackState=status;
          }catch(e){}
        }
      }

      function syncPositionState() {
        if ("mediaSession"in navigator&&"setPositionState"in navigator.mediaSession) {
          try{
            if (Number.isFinite(audio.duration)&&audio.duration>0) {
              navigator.mediaSession.setPositionState({
                  duration:audio.duration,
                  playbackRate:audio.playbackRate||1,
                  position:Math.min(audio.currentTime||0,audio.duration)
              });
            }
          }catch(e){}
        }
      }

      const lockScreenArt=(()=>{
          try{
            const c=document.createElement("canvas");
            c.width=512;
            c.height=512;
            const ctx=c.getContext("2d");
            const grad=ctx.createLinearGradient(0,0,512,512);
            grad.addColorStop(0,"#1c1c24");
            grad.addColorStop(1,"#09090d");
            ctx.fillStyle=grad;
            ctx.fillRect(0,0,512,512);
            ctx.strokeStyle="#ffffff";
            ctx.lineWidth=26;
            ctx.lineCap="round";
            ctx.lineJoin="round";
            ctx.beginPath();
            ctx.moveTo(210,350);
            ctx.lineTo(210,150);
            ctx.lineTo(350,126);
            ctx.lineTo(350,306);
            ctx.stroke();
            ctx.beginPath();
            ctx.arc(174,350,36,0,Math.PI*2);
            ctx.stroke();
            ctx.beginPath();
            ctx.arc(314,326,36,0,Math.PI*2);
            ctx.stroke();
            return c.toDataURL("image/png");
          }catch(e) {
            return"";
          }
      })();

      function updateMediaSession(track) {
        if (!("mediaSession"in navigator))return;

        try{
          navigator.mediaSession.metadata=new MediaMetadata({
              title:track.title,
              artist:cleanSubtitle(track.artist)||"Music Player",
              album:"Music Player",
              artwork:lockScreenArt?[
                {src:lockScreenArt,sizes:"512x512",type:"image/png"}
              ]:[]
          });

          navigator.mediaSession.setActionHandler("play",()=>{
              state.userPaused=false;
              scheduleInterruptionRecovery();
          });
          navigator.mediaSession.setActionHandler("pause",()=>{
              state.userPaused=true;
              stopKeepAlivePulse();
              audio.pause();
          });
          navigator.mediaSession.setActionHandler("stop",()=>{
              state.userPaused=true;
              stopKeepAlivePulse();
              audio.pause();
          });
          navigator.mediaSession.setActionHandler("previoustrack",prevTrack);
          navigator.mediaSession.setActionHandler("nexttrack",()=>nextTrack(false));

          navigator.mediaSession.setActionHandler("seekbackward",details=>{
              const offset=(details&&details.seekOffset)||10;
              audio.currentTime=Math.max(0,audio.currentTime-offset);
              state.lastKnownTime=audio.currentTime;
              syncPositionState();
          });

          navigator.mediaSession.setActionHandler("seekforward",details=>{
              const offset=(details&&details.seekOffset)||10;
              audio.currentTime=Math.min(audio.duration||0,audio.currentTime+offset);
              state.lastKnownTime=audio.currentTime;
              syncPositionState();
          });

          navigator.mediaSession.setActionHandler("seekto",details=>{
              if (details&&Number.isFinite(details.seekTime)) {
                audio.currentTime=details.seekTime;
                state.lastKnownTime=audio.currentTime;
                syncPositionState();
              }
          });
        }catch(error){}
      }

      identifyBtn.addEventListener("click",()=>{
          const track=state.playlist[state.currentIndex];
          if (track)recognizeTrackAudio(track,false);
      });

      $("#playBtn").addEventListener("click",togglePlay);
      $("#prevBtn").addEventListener("click",prevTrack);
      $("#nextBtn").addEventListener("click",()=>nextTrack(false));

      $("#shuffleBtn").addEventListener("click",()=>{
          state.shuffle=!state.shuffle;
          $("#shuffleBtn").classList.toggle("active",state.shuffle);
          dbSaveAppState();
          toast(state.shuffle?"Đã bật phát ngẫu nhiên":"Đã tắt phát ngẫu nhiên");
      });

      $("#repeatBtn").addEventListener("click",()=>{
          state.repeat=(state.repeat+1)%3;
          $("#repeatBtn").classList.toggle("active",state.repeat>0);
          dbSaveAppState();

          toast([
              "Đã tắt lặp",
              "Lặp toàn bộ danh sách",
              "Lặp một bài"
            ][state.repeat]);
      });

      $("#volBtn").addEventListener("click",()=>{
          const answer=prompt(
            "Âm lượng (0–100):",
            String(Math.round(state.volume*100))
          );

          if (answer===null)return;

          const value=Number(answer);

          if (!Number.isFinite(value)) {
            toast("Mức âm lượng không hợp lệ.","err");
            return;
          }

          state.volume=Math.max(0,Math.min(100,value))/100;
          audio.volume=state.volume;
          dbSaveAppState();

          toast("Âm lượng: "+Math.round(state.volume*100)+"%");
      });

      $("#videoBtn").addEventListener("click",()=>{
          audioExtractInput.value="";
          audioExtractInput.click();
      });

      audioExtractInput.addEventListener("change",event=>{
          importVideos(event.target.files);
      });

      $("#bgBtn").addEventListener("click",()=>{
          bgFileInput.value="";
          bgFileInput.click();
      });

      bgFileInput.addEventListener("change",async event=>{
          const file=event.target.files&&event.target.files[0];
          if (!file)return;

          const isVid=file.type.startsWith("video/")||/\.(mp4|mov|m4v|webm|avi)$/i.test(file.name);

          if (isVid) {
            try{
              toast("Đang cài đặt video nền tắt tiếng...","info",1800);
              await dbSaveBackgroundVideo(file);
              try{localStorage.removeItem("phantom_bg");}catch(e){}
              toast("Đã đặt video làm nền (tắt tiếng & tự lặp).","ok");
            }catch(error) {
              toast("Không thể tải video nền này.","err",2800);
            }
            return;
          }

          let tempUrl="";
          try{
            const canvas=document.createElement("canvas");
            const maxDim=800;

            if (typeof createImageBitmap==="function") {
              const bitmap=await createImageBitmap(file);
              const scale=Math.min(1,maxDim/Math.max(bitmap.width,bitmap.height));
              canvas.width=Math.max(1,Math.round(bitmap.width*scale));
              canvas.height=Math.max(1,Math.round(bitmap.height*scale));
              canvas.getContext("2d").drawImage(bitmap,0,0,canvas.width,canvas.height);
              bitmap.close();
            }else{
              tempUrl=URL.createObjectURL(file);
              const image=await new Promise((resolve,reject)=>{
                  const img=new Image();
                  img.onload=()=>resolve(img);
                  img.onerror=()=>reject(new Error("ImageLoadError"));
                  img.src=tempUrl;
              });
              const scale=Math.min(1,maxDim/Math.max(image.naturalWidth,image.naturalHeight));
              canvas.width=Math.max(1,Math.round(image.naturalWidth*scale));
              canvas.height=Math.max(1,Math.round(image.naturalHeight*scale));
              canvas.getContext("2d").drawImage(image,0,0,canvas.width,canvas.height);
            }

            const data=canvas.toDataURL("image/jpeg",0.74);
            canvas.width=0;
            canvas.height=0;

            await dbClearBackgroundVideo();
            localStorage.setItem("phantom_bg",data);
            bgImg.src=data;
            toast("Đã đổi ảnh nền.","ok");
          }catch(error) {
            toast("Không thể xử lý tệp nền này.","err",2800);
          }finally{
            if (tempUrl) {
              try{URL.revokeObjectURL(tempUrl);}catch(e){}
            }
          }
      });

      audio.volume=state.volume;
      switchPage(state.activePage,false);
      renderPlaylist();
      renderVideoList();
      updatePlayUI();
      (async()=>{
          await restoreSavedBackground();
          await restoreSavedLibrary();
          await restoreSavedVideos();
          if (isStandalonePWA()&&state.playlist.length===0&&state.videos.length===0) {
            pwaSyncBanner.hidden=false;
          }
      })();

    </script>
  </body>
</html>
