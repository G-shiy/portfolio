<script lang="ts">
  const scene = [
  [
    {
      "kind": "corona",
      "text": "                                    .   |   ."
    }
  ],
  [
    {
      "kind": "corona",
      "text": "                                 .      |      ."
    }
  ],
  [
    {
      "kind": "corona",
      "text": "                              .     .-*****-.     ."
    }
  ],
  [
    {
      "kind": "corona",
      "text": "                            --    .'"
    },
    {
      "kind": "disk",
      "text": "#########"
    },
    {
      "kind": "corona",
      "text": "'.    --"
    }
  ],
  [
    {
      "kind": "corona",
      "text": "                                 /"
    },
    {
      "kind": "disk",
      "text": "#############"
    },
    {
      "kind": "corona",
      "text": "\\"
    }
  ],
  [
    {
      "kind": "corona",
      "text": "                           - -  |"
    },
    {
      "kind": "disk",
      "text": "###############"
    },
    {
      "kind": "corona",
      "text": "|  - -"
    }
  ],
  [
    {
      "kind": "corona",
      "text": "                                 \\"
    },
    {
      "kind": "disk",
      "text": "#############"
    },
    {
      "kind": "corona",
      "text": "/"
    }
  ],
  [
    {
      "kind": "corona",
      "text": "                            --    '."
    },
    {
      "kind": "disk",
      "text": "#########"
    },
    {
      "kind": "corona",
      "text": ".'    --"
    }
  ],
  [
    {
      "kind": "corona",
      "text": "                              .     '-*****-'     ."
    }
  ],
  [
    {
      "kind": "corona",
      "text": "                                 '      |      '"
    }
  ],
  [
    {
      "kind": "corona",
      "text": "                                    '   |   '"
    }
  ],
  [],
  [
    {
      "kind": "worm",
      "text": "                                  __..-----..__"
    }
  ],
  [
    {
      "kind": "worm",
      "text": "                              _.-' . / | \\ . '-._"
    }
  ],
  [
    {
      "kind": "worm",
      "text": "                            .' . / / / | \\ \\ \\ . '."
    }
  ],
  [
    {
      "kind": "worm",
      "text": "                           /  / / .-----------. \\ \\  \\"
    }
  ],
  [
    {
      "kind": "worm",
      "text": "                          |  / .-'"
    },
    {
      "kind": "teeth",
      "text": " V V V V V V "
    },
    {
      "kind": "worm",
      "text": "'-. \\  |"
    }
  ],
  [
    {
      "kind": "worm",
      "text": "                          | | /"
    },
    {
      "kind": "teeth",
      "text": " >  v v v v v  < "
    },
    {
      "kind": "worm",
      "text": "\\ | |"
    }
  ],
  [
    {
      "kind": "worm",
      "text": "                          | | |"
    },
    {
      "kind": "teeth",
      "text": " >>           << "
    },
    {
      "kind": "worm",
      "text": "| | |"
    }
  ],
  [
    {
      "kind": "worm",
      "text": "                          | | |"
    },
    {
      "kind": "teeth",
      "text": " >>           << "
    },
    {
      "kind": "worm",
      "text": "| | |"
    }
  ],
  [
    {
      "kind": "worm",
      "text": "                          | | \\"
    },
    {
      "kind": "teeth",
      "text": " >  ^ ^ ^ ^ ^  < "
    },
    {
      "kind": "worm",
      "text": "/ | |"
    }
  ],
  [
    {
      "kind": "worm",
      "text": "                           \\ \\ '-."
    },
    {
      "kind": "teeth",
      "text": " A A A A A "
    },
    {
      "kind": "worm",
      "text": ".-' / /"
    }
  ],
  [
    {
      "kind": "worm",
      "text": "                            '. \\ \\ '-------' / / .'"
    }
  ],
  [
    {
      "kind": "worm",
      "text": "                              '-._\\_________/_.-'"
    }
  ],
  [
    {
      "kind": "worm",
      "text": "                               /==="
    },
    {
      "kind": "shadow",
      "text": ":::::::::"
    },
    {
      "kind": "worm",
      "text": "===\\"
    }
  ],
  [
    {
      "kind": "worm",
      "text": "                              /===="
    },
    {
      "kind": "shadow",
      "text": "::::::::::"
    },
    {
      "kind": "worm",
      "text": "====\\"
    }
  ],
  [
    {
      "kind": "worm",
      "text": "                             /====="
    },
    {
      "kind": "shadow",
      "text": ":::::::::::"
    },
    {
      "kind": "worm",
      "text": "=====\\"
    }
  ],
  [
    {
      "kind": "dune",
      "text": "          __..--..__        "
    },
    {
      "kind": "worm",
      "text": "/======"
    },
    {
      "kind": "shadow",
      "text": "::::::::::::"
    },
    {
      "kind": "worm",
      "text": "======\\"
    }
  ],
  [
    {
      "kind": "dune",
      "text": "      _.-'         '-._    "
    },
    {
      "kind": "worm",
      "text": "/======="
    },
    {
      "kind": "shadow",
      "text": ":::::::::::::"
    },
    {
      "kind": "worm",
      "text": "=======\\"
    }
  ],
  [
    {
      "kind": "dune",
      "text": "   .-'    "
    },
    {
      "kind": "sand",
      "text": ". . . ."
    },
    {
      "kind": "dune",
      "text": "      '-."
    },
    {
      "kind": "worm",
      "text": "/========"
    },
    {
      "kind": "shadow",
      "text": "::::::::::::::"
    },
    {
      "kind": "worm",
      "text": "========\\"
    },
    {
      "kind": "dune",
      "text": "       __.._"
    }
  ],
  [
    {
      "kind": "dune",
      "text": ".-'    "
    },
    {
      "kind": "sand",
      "text": ". . . . . ."
    },
    {
      "kind": "dune",
      "text": "        '-._"
    },
    {
      "kind": "worm",
      "text": "====="
    },
    {
      "kind": "shadow",
      "text": ":::::::::::::::"
    },
    {
      "kind": "worm",
      "text": "====="
    },
    {
      "kind": "dune",
      "text": "__..--''      '-._"
    }
  ],
  [
    {
      "kind": "dune",
      "text": "    "
    },
    {
      "kind": "sand",
      "text": ". . . . . . ."
    },
    {
      "kind": "dune",
      "text": "             ''--..__"
    },
    {
      "kind": "worm",
      "text": ":::::::::::"
    },
    {
      "kind": "dune",
      "text": "_.--''        "
    },
    {
      "kind": "sand",
      "text": ". . ."
    },
    {
      "kind": "dune",
      "text": "    '-."
    }
  ],
  [
    {
      "kind": "shadow",
      "text": "..________________                    ''--..--''          "
    },
    {
      "kind": "sand",
      "text": ". . . . . ."
    }
  ],
  [
    {
      "kind": "shadow",
      "text": "                  ''---..____                        "
    },
    {
      "kind": "sand",
      "text": ". . . . . . . ."
    }
  ],
  [
    {
      "kind": "dune",
      "text": "       __..---''---..__       ''--..___         "
    },
    {
      "kind": "sand",
      "text": ". . . . . . . . . ."
    },
    {
      "kind": "dune",
      "text": "       _.."
    }
  ],
  [
    {
      "kind": "dune",
      "text": "__..--'               ''--..__        ''--..___                  __..--''"
    }
  ],
  [
    {
      "kind": "dune",
      "text": "     "
    },
    {
      "kind": "sand",
      "text": ".    .    .    ."
    },
    {
      "kind": "dune",
      "text": "         ''--..__        ''---..____..---''"
    }
  ],
  [
    {
      "kind": "shadow",
      "text": "__       "
    },
    {
      "kind": "sand",
      "text": ".    .    .    .    ."
    },
    {
      "kind": "shadow",
      "text": "        ''--..__"
    }
  ],
  [
    {
      "kind": "shadow",
      "text": "  ''---..____       "
    },
    {
      "kind": "sand",
      "text": ".    .    .    ."
    },
    {
      "kind": "shadow",
      "text": "         ''---..____"
    }
  ],
  [
    {
      "kind": "sand",
      "text": "              .       .        .       .         .       .       ."
    }
  ]
];
</script>

<div class="desert-ending container" aria-hidden="true">
  <pre class="ascii-art">{#each scene as row}{#each row as segment}<span class={segment.kind}>{segment.text}</span>{/each}{"\n"}{/each}</pre>
</div>

<style>
  .desert-ending {
    display: grid;
    justify-items: center;
    padding-block: var(--space-4) var(--space-6);
    min-width: 0;
  }

  .ascii-art {
    margin: 0;
    font-family: "JetBrains Mono", monospace;
    font-size: clamp(5px, 1.2vw, 12px);
    line-height: 1;
    letter-spacing: 0;
    white-space: pre;
    color: #B39A70;
    opacity: 0.8;
    user-select: none;
    pointer-events: none;
  }

  .corona { color: #e6b465; }
  .disk { color: #627087; }
  .worm { color: #ce8d70; }
  .teeth { color: #fff0cf; }
  .dune { color: #d2ae75; }
  .sand { color: #b39a70; }
  .shadow { color: #80634d; }

  @media (max-width: 42.5rem) {
    .ascii-art { font-size: clamp(5px, 1.45vw, 9px); }
  }
</style>
