{
  "log": {
    "loglevel": "warning"
  },
  "inbounds": [
    {
      "port": 1080,
      "listen": "127.0.0.1",
      "protocol": "socks",
      "settings": {
        "auth": "noauth",
        "udp": true
      }
    }
  ],
  "outbounds": [
    {
      "tag": "node",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "geosite:epicgames",
            "full:mohammadamin.mhmdamynsgry10.workers.dev"
          ]
        }
      }
    },
    {
      "tag": "node_2",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://8.8.8.8/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_3",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "8.8.8.8",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_4",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "78.157.42.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "geosite:epicgames"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_5",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "8.8.8.8",
          "domains": [
            "full:mohammadamin.mhmdamynsgry10.workers.dev"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_6",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_7",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_8",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_9",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "mohammadamin.mhmdamynsgry10.workers.dev",
          "port": 80,
          "users": [
            {
              "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_10",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_11",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mhmdamynsgry10.workers.dev",
          "path": "/eyJqdW5rIjoicGV0YjRZemFTelJtRW4iLCJwcm90b2NvbCI6InZsIiwibW9kZSI6InByb3h5aXAiLCJwYW5lbElQcyI6W119?ed=2560"
        }
      }
    },
    {
      "tag": "node_12",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_13",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "geosite:epicgames",
            "full:www.speedtest.net"
          ]
        }
      }
    },
    {
      "tag": "node_14",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://8.8.8.8/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_15",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "8.8.8.8",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_16",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "78.157.42.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "geosite:epicgames"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_17",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "8.8.8.8",
          "domains": [
            "full:www.speedtest.net"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_18",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_19",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_20",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_21",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "www.speedtest.net",
          "port": 80,
          "users": [
            {
              "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_22",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_23",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mhmdamynsgry10.workers.dev",
          "path": "/eyJqdW5rIjoiSlJzaTE0RkUiLCJwcm90b2NvbCI6InZsIiwibW9kZSI6InByb3h5aXAiLCJwYW5lbElQcyI6W119?ed=2560"
        }
      }
    },
    {
      "tag": "node_24",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_25",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "geosite:epicgames"
          ]
        }
      }
    },
    {
      "tag": "node_26",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://8.8.8.8/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_27",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "8.8.8.8",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_28",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "78.157.42.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "geosite:epicgames"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_29",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_30",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_31",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_32",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "188.114.96.0",
          "port": 80,
          "users": [
            {
              "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_33",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_34",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mhmdamynsgry10.workers.dev",
          "path": "/eyJqdW5rIjoiM1YwTHo1eFA1cmVTWWtEIiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_35",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_36",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "geosite:epicgames"
          ]
        }
      }
    },
    {
      "tag": "node_37",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://8.8.8.8/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_38",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "8.8.8.8",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_39",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "78.157.42.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "geosite:epicgames"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_40",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_41",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_42",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_43",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "188.114.97.0",
          "port": 80,
          "users": [
            {
              "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_44",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_45",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mhmdamynsgry10.workers.dev",
          "path": "/eyJqdW5rIjoiN2NleGNOcU9sbVQiLCJwcm90b2NvbCI6InZsIiwibW9kZSI6InByb3h5aXAiLCJwYW5lbElQcyI6W119?ed=2560"
        }
      }
    },
    {
      "tag": "node_46",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_47",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "geosite:epicgames",
            "full:mohammadamin.mhmdamynsgry10.workers.dev"
          ]
        }
      }
    },
    {
      "tag": "node_48",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://8.8.8.8/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_49",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "8.8.8.8",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_50",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "78.157.42.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "geosite:epicgames"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_51",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "8.8.8.8",
          "domains": [
            "full:mohammadamin.mhmdamynsgry10.workers.dev"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_52",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_53",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_54",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_55",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "mohammadamin.mhmdamynsgry10.workers.dev",
          "port": 8080,
          "users": [
            {
              "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_56",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_57",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mhmdamynsgry10.workers.dev",
          "path": "/eyJqdW5rIjoiWXdVUjlLeUtzWFJxUWlpIiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_58",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_59",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "geosite:epicgames",
            "full:www.speedtest.net"
          ]
        }
      }
    },
    {
      "tag": "node_60",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://8.8.8.8/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_61",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "8.8.8.8",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_62",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "78.157.42.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "geosite:epicgames"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_63",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "8.8.8.8",
          "domains": [
            "full:www.speedtest.net"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_64",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_65",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_66",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_67",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "www.speedtest.net",
          "port": 8080,
          "users": [
            {
              "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_68",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_69",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mhmdamynsgry10.workers.dev",
          "path": "/eyJqdW5rIjoicDZKaHc2WHZ2TDB3IiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_70",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_71",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "geosite:epicgames"
          ]
        }
      }
    },
    {
      "tag": "node_72",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://8.8.8.8/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_73",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "8.8.8.8",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_74",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "78.157.42.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "geosite:epicgames"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_75",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_76",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_77",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_78",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "188.114.96.0",
          "port": 8080,
          "users": [
            {
              "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_79",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_80",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mhmdamynsgry10.workers.dev",
          "path": "/eyJqdW5rIjoiVDR4VnlGVWlQS2hxdUQiLCJwcm90b2NvbCI6InZsIiwibW9kZSI6InByb3h5aXAiLCJwYW5lbElQcyI6W119?ed=2560"
        }
      }
    },
    {
      "tag": "node_81",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_82",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "geosite:epicgames"
          ]
        }
      }
    },
    {
      "tag": "node_83",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://8.8.8.8/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_84",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "8.8.8.8",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_85",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "78.157.42.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "geosite:epicgames"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_86",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_87",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_88",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_89",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "188.114.97.0",
          "port": 8080,
          "users": [
            {
              "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_90",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_91",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mhmdamynsgry10.workers.dev",
          "path": "/eyJqdW5rIjoiV0NNVW9GY2N5IiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_92",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_93",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "geosite:epicgames",
            "full:mohammadamin.mhmdamynsgry10.workers.dev"
          ]
        }
      }
    },
    {
      "tag": "node_94",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://8.8.8.8/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_95",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "8.8.8.8",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_96",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "78.157.42.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "geosite:epicgames"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_97",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "8.8.8.8",
          "domains": [
            "full:mohammadamin.mhmdamynsgry10.workers.dev"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_98",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_99",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_100",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_101",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "mohammadamin.mhmdamynsgry10.workers.dev",
          "port": 8880,
          "users": [
            {
              "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_102",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_103",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mhmdamynsgry10.workers.dev",
          "path": "/eyJqdW5rIjoiU2JzVDBTQW9TRDJ4cHkiLCJwcm90b2NvbCI6InZsIiwibW9kZSI6InByb3h5aXAiLCJwYW5lbElQcyI6W119?ed=2560"
        }
      }
    },
    {
      "tag": "node_104",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_105",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "geosite:epicgames",
            "full:www.speedtest.net"
          ]
        }
      }
    },
    {
      "tag": "node_106",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://8.8.8.8/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_107",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "8.8.8.8",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_108",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "78.157.42.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "geosite:epicgames"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_109",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "8.8.8.8",
          "domains": [
            "full:www.speedtest.net"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_110",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_111",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_112",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_113",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "www.speedtest.net",
          "port": 8880,
          "users": [
            {
              "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_114",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_115",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mhmdamynsgry10.workers.dev",
          "path": "/eyJqdW5rIjoieUJRa1RjbWxFczFxWCIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_116",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_117",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "geosite:epicgames"
          ]
        }
      }
    },
    {
      "tag": "node_118",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://8.8.8.8/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_119",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "8.8.8.8",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_120",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "78.157.42.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "geosite:epicgames"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_121",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_122",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_123",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_124",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "188.114.96.0",
          "port": 8880,
          "users": [
            {
              "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_125",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_126",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mhmdamynsgry10.workers.dev",
          "path": "/eyJqdW5rIjoiUDBPUnVVSG1FeiIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_127",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_128",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "geosite:epicgames"
          ]
        }
      }
    },
    {
      "tag": "node_129",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://8.8.8.8/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_130",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "8.8.8.8",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_131",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "78.157.42.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "geosite:epicgames"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_132",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_133",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_134",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_135",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "188.114.97.0",
          "port": 8880,
          "users": [
            {
              "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_136",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_137",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mhmdamynsgry10.workers.dev",
          "path": "/eyJqdW5rIjoibGlOVFo1MDFnTloyIiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_138",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_139",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "geosite:epicgames",
            "full:mohammadamin.mhmdamynsgry10.workers.dev"
          ]
        }
      }
    },
    {
      "tag": "node_140",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://8.8.8.8/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_141",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "8.8.8.8",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_142",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "78.157.42.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "geosite:epicgames"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_143",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "8.8.8.8",
          "domains": [
            "full:mohammadamin.mhmdamynsgry10.workers.dev"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_144",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_145",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_146",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_147",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "mohammadamin.mhmdamynsgry10.workers.dev",
          "port": 2052,
          "users": [
            {
              "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_148",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_149",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mhmdamynsgry10.workers.dev",
          "path": "/eyJqdW5rIjoiV2pXQk9EZm1EbkxPZnpqIiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_150",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_151",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "geosite:epicgames",
            "full:www.speedtest.net"
          ]
        }
      }
    },
    {
      "tag": "node_152",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://8.8.8.8/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_153",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "8.8.8.8",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_154",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "78.157.42.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "geosite:epicgames"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_155",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "8.8.8.8",
          "domains": [
            "full:www.speedtest.net"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_156",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_157",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_158",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_159",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "www.speedtest.net",
          "port": 2052,
          "users": [
            {
              "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_160",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_161",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mhmdamynsgry10.workers.dev",
          "path": "/eyJqdW5rIjoiQ0lGSnMyUmlCSiIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_162",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_163",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "geosite:epicgames"
          ]
        }
      }
    },
    {
      "tag": "node_164",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://8.8.8.8/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_165",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "8.8.8.8",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_166",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "78.157.42.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "geosite:epicgames"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_167",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_168",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_169",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_170",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "188.114.96.0",
          "port": 2052,
          "users": [
            {
              "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_171",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_172",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mhmdamynsgry10.workers.dev",
          "path": "/eyJqdW5rIjoiR2FWNEVaZ3hhVVVSbkpiIiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_173",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_174",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "geosite:epicgames"
          ]
        }
      }
    },
    {
      "tag": "node_175",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://8.8.8.8/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_176",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "8.8.8.8",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_177",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "78.157.42.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "geosite:epicgames"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_178",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_179",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_180",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_181",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "188.114.97.0",
          "port": 2052,
          "users": [
            {
              "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_182",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_183",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mhmdamynsgry10.workers.dev",
          "path": "/eyJqdW5rIjoiWklvNmlOdkRPMXpnIiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_184",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_185",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "geosite:epicgames",
            "full:mohammadamin.mhmdamynsgry10.workers.dev"
          ]
        }
      }
    },
    {
      "tag": "node_186",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://8.8.8.8/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_187",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "8.8.8.8",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_188",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "78.157.42.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "geosite:epicgames"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_189",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "8.8.8.8",
          "domains": [
            "full:mohammadamin.mhmdamynsgry10.workers.dev"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_190",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_191",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_192",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_193",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "mohammadamin.mhmdamynsgry10.workers.dev",
          "port": 2082,
          "users": [
            {
              "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_194",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_195",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mhmdamynsgry10.workers.dev",
          "path": "/eyJqdW5rIjoiazJLbEM0MTdJMkZyZ1kiLCJwcm90b2NvbCI6InZsIiwibW9kZSI6InByb3h5aXAiLCJwYW5lbElQcyI6W119?ed=2560"
        }
      }
    },
    {
      "tag": "node_196",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_197",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "geosite:epicgames",
            "full:www.speedtest.net"
          ]
        }
      }
    },
    {
      "tag": "node_198",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://8.8.8.8/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_199",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "8.8.8.8",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_200",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "78.157.42.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "geosite:epicgames"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_201",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "8.8.8.8",
          "domains": [
            "full:www.speedtest.net"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_202",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_203",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_204",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_205",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "www.speedtest.net",
          "port": 2082,
          "users": [
            {
              "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_206",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_207",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mhmdamynsgry10.workers.dev",
          "path": "/eyJqdW5rIjoiUmw0Uk5iZ2NUVCIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_208",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_209",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "geosite:epicgames"
          ]
        }
      }
    },
    {
      "tag": "node_210",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://8.8.8.8/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_211",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "8.8.8.8",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_212",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "78.157.42.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "geosite:epicgames"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_213",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_214",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_215",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_216",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "188.114.96.0",
          "port": 2082,
          "users": [
            {
              "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_217",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_218",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mhmdamynsgry10.workers.dev",
          "path": "/eyJqdW5rIjoidDdTcnVRU29lZWx3IiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_219",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_220",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "geosite:epicgames"
          ]
        }
      }
    },
    {
      "tag": "node_221",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://8.8.8.8/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_222",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "8.8.8.8",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_223",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "78.157.42.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "geosite:epicgames"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_224",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_225",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_226",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_227",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "188.114.97.0",
          "port": 2082,
          "users": [
            {
              "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_228",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_229",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mhmdamynsgry10.workers.dev",
          "path": "/eyJqdW5rIjoiMW1JQnFpOVdZN0tUOEVUIiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_230",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_231",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "geosite:epicgames",
            "full:mohammadamin.mhmdamynsgry10.workers.dev"
          ]
        }
      }
    },
    {
      "tag": "node_232",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://8.8.8.8/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_233",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "8.8.8.8",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_234",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "78.157.42.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "geosite:epicgames"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_235",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "8.8.8.8",
          "domains": [
            "full:mohammadamin.mhmdamynsgry10.workers.dev"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_236",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_237",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_238",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_239",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "mohammadamin.mhmdamynsgry10.workers.dev",
          "port": 443,
          "users": [
            {
              "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_240",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_241",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mhmdamynsgry10.workers.dev",
          "path": "/eyJqdW5rIjoibEtBNmR6UHV2cnE5YiIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_242",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_243",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "geosite:epicgames",
            "full:www.speedtest.net"
          ]
        }
      }
    },
    {
      "tag": "node_244",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://8.8.8.8/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_245",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "8.8.8.8",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_246",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "78.157.42.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "geosite:epicgames"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_247",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "8.8.8.8",
          "domains": [
            "full:www.speedtest.net"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_248",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_249",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_250",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_251",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "www.speedtest.net",
          "port": 443,
          "users": [
            {
              "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_252",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_253",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mhmdamynsgry10.workers.dev",
          "path": "/eyJqdW5rIjoiaXd0Q0t5QzR5eHNTYkpLIiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_254",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_255",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "geosite:epicgames"
          ]
        }
      }
    },
    {
      "tag": "node_256",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://8.8.8.8/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_257",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "8.8.8.8",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_258",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "78.157.42.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "geosite:epicgames"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_259",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_260",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_261",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_262",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "188.114.96.0",
          "port": 443,
          "users": [
            {
              "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_263",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_264",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mhmdamynsgry10.workers.dev",
          "path": "/eyJqdW5rIjoiTk90V0tPanFKZ09QY200IiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_265",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_266",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "geosite:epicgames"
          ]
        }
      }
    },
    {
      "tag": "node_267",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://8.8.8.8/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_268",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "8.8.8.8",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_269",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "78.157.42.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "geosite:epicgames"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_270",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_271",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_272",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_273",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "188.114.97.0",
          "port": 443,
          "users": [
            {
              "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_274",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_275",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mhmdamynsgry10.workers.dev",
          "path": "/eyJqdW5rIjoiTDlaMlR5dWdQcndUIiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_276",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_277",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "geosite:epicgames",
            "full:mohammadamin.mhmdamynsgry10.workers.dev"
          ]
        }
      }
    },
    {
      "tag": "node_278",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://8.8.8.8/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_279",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "8.8.8.8",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_280",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "78.157.42.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "geosite:epicgames"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_281",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "8.8.8.8",
          "domains": [
            "full:mohammadamin.mhmdamynsgry10.workers.dev"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_282",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_283",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_284",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_285",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "mohammadamin.mhmdamynsgry10.workers.dev",
          "port": 8443,
          "users": [
            {
              "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_286",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_287",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mhmdamynsgry10.workers.dev",
          "path": "/eyJqdW5rIjoiNjU0cmZtZ1VkIiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_288",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_289",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "geosite:epicgames",
            "full:www.speedtest.net"
          ]
        }
      }
    },
    {
      "tag": "node_290",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://8.8.8.8/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_291",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "8.8.8.8",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_292",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "78.157.42.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "geosite:epicgames"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_293",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "8.8.8.8",
          "domains": [
            "full:www.speedtest.net"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_294",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_295",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_296",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_297",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "www.speedtest.net",
          "port": 8443,
          "users": [
            {
              "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_298",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_299",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mhmdamynsgry10.workers.dev",
          "path": "/eyJqdW5rIjoiSlJBN0pCM1oiLCJwcm90b2NvbCI6InZsIiwibW9kZSI6InByb3h5aXAiLCJwYW5lbElQcyI6W119?ed=2560"
        }
      }
    },
    {
      "tag": "node_300",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_301",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "geosite:epicgames"
          ]
        }
      }
    },
    {
      "tag": "node_302",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://8.8.8.8/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_303",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "8.8.8.8",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_304",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "78.157.42.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "geosite:epicgames"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_305",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_306",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_307",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_308",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "188.114.96.0",
          "port": 8443,
          "users": [
            {
              "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_309",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_310",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mhmdamynsgry10.workers.dev",
          "path": "/eyJqdW5rIjoiSjNvOTBpbGc2IiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_311",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_312",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "geosite:epicgames"
          ]
        }
      }
    },
    {
      "tag": "node_313",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://8.8.8.8/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_314",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "8.8.8.8",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_315",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "78.157.42.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "geosite:epicgames"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_316",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_317",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_318",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_319",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "188.114.97.0",
          "port": 8443,
          "users": [
            {
              "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_320",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_321",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mhmdamynsgry10.workers.dev",
          "path": "/eyJqdW5rIjoiOThSSEZPMlNlbWhsVWNraCIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_322",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_323",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "geosite:epicgames",
            "full:mohammadamin.mhmdamynsgry10.workers.dev"
          ]
        }
      }
    },
    {
      "tag": "node_324",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://8.8.8.8/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_325",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "8.8.8.8",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_326",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "78.157.42.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "geosite:epicgames"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_327",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "8.8.8.8",
          "domains": [
            "full:mohammadamin.mhmdamynsgry10.workers.dev"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_328",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_329",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_330",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_331",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "mohammadamin.mhmdamynsgry10.workers.dev",
          "port": 2096,
          "users": [
            {
              "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_332",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_333",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mhmdamynsgry10.workers.dev",
          "path": "/eyJqdW5rIjoiYUphUWpid0UiLCJwcm90b2NvbCI6InZsIiwibW9kZSI6InByb3h5aXAiLCJwYW5lbElQcyI6W119?ed=2560"
        }
      }
    },
    {
      "tag": "node_334",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_335",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "geosite:epicgames",
            "full:www.speedtest.net"
          ]
        }
      }
    },
    {
      "tag": "node_336",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://8.8.8.8/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_337",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "8.8.8.8",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_338",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "78.157.42.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "geosite:epicgames"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_339",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "8.8.8.8",
          "domains": [
            "full:www.speedtest.net"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_340",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_341",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_342",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_343",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "www.speedtest.net",
          "port": 2096,
          "users": [
            {
              "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_344",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_345",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mhmdamynsgry10.workers.dev",
          "path": "/eyJqdW5rIjoiUlk3Ynk2aHpLc2NlUyIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_346",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_347",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "geosite:epicgames"
          ]
        }
      }
    },
    {
      "tag": "node_348",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://8.8.8.8/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_349",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "8.8.8.8",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_350",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "78.157.42.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "geosite:epicgames"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_351",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_352",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_353",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_354",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "188.114.96.0",
          "port": 2096,
          "users": [
            {
              "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_355",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_356",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mhmdamynsgry10.workers.dev",
          "path": "/eyJqdW5rIjoiWkdJa3RtY1dNdHgyVWM2IiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_357",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_358",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "geosite:epicgames"
          ]
        }
      }
    },
    {
      "tag": "node_359",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://8.8.8.8/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_360",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "8.8.8.8",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_361",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "78.157.42.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "geosite:epicgames"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_362",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_363",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_364",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_365",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "188.114.97.0",
          "port": 2096,
          "users": [
            {
              "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_366",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_367",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mhmdamynsgry10.workers.dev",
          "path": "/eyJqdW5rIjoiWFNvWXY3Y3RaZXdDIiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_368",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_369",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "geosite:epicgames",
            "full:mohammadamin.mhmdamynsgry10.workers.dev",
            "full:www.speedtest.net"
          ]
        }
      }
    },
    {
      "tag": "node_370",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://8.8.8.8/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_371",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "8.8.8.8",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_372",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "78.157.42.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "geosite:epicgames"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_373",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "8.8.8.8",
          "domains": [
            "full:mohammadamin.mhmdamynsgry10.workers.dev",
            "full:www.speedtest.net"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_374",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_375",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_376",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_377",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "mohammadamin.mhmdamynsgry10.workers.dev",
          "port": 80,
          "users": [
            {
              "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_378",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_379",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mhmdamynsgry10.workers.dev",
          "path": "/eyJqdW5rIjoicGV0YjRZemFTelJtRW4iLCJwcm90b2NvbCI6InZsIiwibW9kZSI6InByb3h5aXAiLCJwYW5lbElQcyI6W119?ed=2560"
        }
      }
    },
    {
      "tag": "node_380",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "www.speedtest.net",
          "port": 80,
          "users": [
            {
              "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_381",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_382",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mhmdamynsgry10.workers.dev",
          "path": "/eyJqdW5rIjoiSlJzaTE0RkUiLCJwcm90b2NvbCI6InZsIiwibW9kZSI6InByb3h5aXAiLCJwYW5lbElQcyI6W119?ed=2560"
        }
      }
    },
    {
      "tag": "node_383",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "188.114.96.0",
          "port": 80,
          "users": [
            {
              "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_384",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_385",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mhmdamynsgry10.workers.dev",
          "path": "/eyJqdW5rIjoiM1YwTHo1eFA1cmVTWWtEIiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_386",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "188.114.97.0",
          "port": 80,
          "users": [
            {
              "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_387",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_388",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mhmdamynsgry10.workers.dev",
          "path": "/eyJqdW5rIjoiN2NleGNOcU9sbVQiLCJwcm90b2NvbCI6InZsIiwibW9kZSI6InByb3h5aXAiLCJwYW5lbElQcyI6W119?ed=2560"
        }
      }
    },
    {
      "tag": "node_389",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "mohammadamin.mhmdamynsgry10.workers.dev",
          "port": 8080,
          "users": [
            {
              "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_390",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_391",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mhmdamynsgry10.workers.dev",
          "path": "/eyJqdW5rIjoiWXdVUjlLeUtzWFJxUWlpIiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_392",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "www.speedtest.net",
          "port": 8080,
          "users": [
            {
              "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_393",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_394",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mhmdamynsgry10.workers.dev",
          "path": "/eyJqdW5rIjoicDZKaHc2WHZ2TDB3IiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_395",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "188.114.96.0",
          "port": 8080,
          "users": [
            {
              "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_396",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_397",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mhmdamynsgry10.workers.dev",
          "path": "/eyJqdW5rIjoiVDR4VnlGVWlQS2hxdUQiLCJwcm90b2NvbCI6InZsIiwibW9kZSI6InByb3h5aXAiLCJwYW5lbElQcyI6W119?ed=2560"
        }
      }
    },
    {
      "tag": "node_398",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "188.114.97.0",
          "port": 8080,
          "users": [
            {
              "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_399",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_400",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mhmdamynsgry10.workers.dev",
          "path": "/eyJqdW5rIjoiV0NNVW9GY2N5IiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_401",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "mohammadamin.mhmdamynsgry10.workers.dev",
          "port": 8880,
          "users": [
            {
              "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_402",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_403",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mhmdamynsgry10.workers.dev",
          "path": "/eyJqdW5rIjoiU2JzVDBTQW9TRDJ4cHkiLCJwcm90b2NvbCI6InZsIiwibW9kZSI6InByb3h5aXAiLCJwYW5lbElQcyI6W119?ed=2560"
        }
      }
    },
    {
      "tag": "node_404",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "www.speedtest.net",
          "port": 8880,
          "users": [
            {
              "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_405",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_406",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mhmdamynsgry10.workers.dev",
          "path": "/eyJqdW5rIjoieUJRa1RjbWxFczFxWCIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_407",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "188.114.96.0",
          "port": 8880,
          "users": [
            {
              "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_408",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_409",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mhmdamynsgry10.workers.dev",
          "path": "/eyJqdW5rIjoiUDBPUnVVSG1FeiIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_410",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "188.114.97.0",
          "port": 8880,
          "users": [
            {
              "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_411",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_412",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mhmdamynsgry10.workers.dev",
          "path": "/eyJqdW5rIjoibGlOVFo1MDFnTloyIiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_413",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "mohammadamin.mhmdamynsgry10.workers.dev",
          "port": 2052,
          "users": [
            {
              "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_414",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_415",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mhmdamynsgry10.workers.dev",
          "path": "/eyJqdW5rIjoiV2pXQk9EZm1EbkxPZnpqIiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_416",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "www.speedtest.net",
          "port": 2052,
          "users": [
            {
              "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_417",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_418",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mhmdamynsgry10.workers.dev",
          "path": "/eyJqdW5rIjoiQ0lGSnMyUmlCSiIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_419",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "188.114.96.0",
          "port": 2052,
          "users": [
            {
              "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_420",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_421",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mhmdamynsgry10.workers.dev",
          "path": "/eyJqdW5rIjoiR2FWNEVaZ3hhVVVSbkpiIiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_422",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "188.114.97.0",
          "port": 2052,
          "users": [
            {
              "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_423",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_424",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mhmdamynsgry10.workers.dev",
          "path": "/eyJqdW5rIjoiWklvNmlOdkRPMXpnIiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_425",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "mohammadamin.mhmdamynsgry10.workers.dev",
          "port": 2082,
          "users": [
            {
              "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_426",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_427",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mhmdamynsgry10.workers.dev",
          "path": "/eyJqdW5rIjoiazJLbEM0MTdJMkZyZ1kiLCJwcm90b2NvbCI6InZsIiwibW9kZSI6InByb3h5aXAiLCJwYW5lbElQcyI6W119?ed=2560"
        }
      }
    },
    {
      "tag": "node_428",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "www.speedtest.net",
          "port": 2082,
          "users": [
            {
              "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_429",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_430",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mhmdamynsgry10.workers.dev",
          "path": "/eyJqdW5rIjoiUmw0Uk5iZ2NUVCIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_431",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "188.114.96.0",
          "port": 2082,
          "users": [
            {
              "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_432",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_433",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mhmdamynsgry10.workers.dev",
          "path": "/eyJqdW5rIjoidDdTcnVRU29lZWx3IiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_434",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "188.114.97.0",
          "port": 2082,
          "users": [
            {
              "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_435",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_436",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mhmdamynsgry10.workers.dev",
          "path": "/eyJqdW5rIjoiMW1JQnFpOVdZN0tUOEVUIiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_437",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "mohammadamin.mhmdamynsgry10.workers.dev",
          "port": 443,
          "users": [
            {
              "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_438",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_439",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mhmdamynsgry10.workers.dev",
          "path": "/eyJqdW5rIjoibEtBNmR6UHV2cnE5YiIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_440",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "www.speedtest.net",
          "port": 443,
          "users": [
            {
              "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_441",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_442",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mhmdamynsgry10.workers.dev",
          "path": "/eyJqdW5rIjoiaXd0Q0t5QzR5eHNTYkpLIiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_443",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "188.114.96.0",
          "port": 443,
          "users": [
            {
              "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_444",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_445",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mhmdamynsgry10.workers.dev",
          "path": "/eyJqdW5rIjoiTk90V0tPanFKZ09QY200IiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_446",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "188.114.97.0",
          "port": 443,
          "users": [
            {
              "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_447",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_448",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mhmdamynsgry10.workers.dev",
          "path": "/eyJqdW5rIjoiTDlaMlR5dWdQcndUIiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_449",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "mohammadamin.mhmdamynsgry10.workers.dev",
          "port": 8443,
          "users": [
            {
              "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_450",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_451",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mhmdamynsgry10.workers.dev",
          "path": "/eyJqdW5rIjoiNjU0cmZtZ1VkIiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_452",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "www.speedtest.net",
          "port": 8443,
          "users": [
            {
              "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_453",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_454",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mhmdamynsgry10.workers.dev",
          "path": "/eyJqdW5rIjoiSlJBN0pCM1oiLCJwcm90b2NvbCI6InZsIiwibW9kZSI6InByb3h5aXAiLCJwYW5lbElQcyI6W119?ed=2560"
        }
      }
    },
    {
      "tag": "node_455",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "188.114.96.0",
          "port": 8443,
          "users": [
            {
              "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_456",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_457",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mhmdamynsgry10.workers.dev",
          "path": "/eyJqdW5rIjoiSjNvOTBpbGc2IiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_458",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "188.114.97.0",
          "port": 8443,
          "users": [
            {
              "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_459",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_460",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mhmdamynsgry10.workers.dev",
          "path": "/eyJqdW5rIjoiOThSSEZPMlNlbWhsVWNraCIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_461",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "mohammadamin.mhmdamynsgry10.workers.dev",
          "port": 2096,
          "users": [
            {
              "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_462",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_463",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mhmdamynsgry10.workers.dev",
          "path": "/eyJqdW5rIjoiYUphUWpid0UiLCJwcm90b2NvbCI6InZsIiwibW9kZSI6InByb3h5aXAiLCJwYW5lbElQcyI6W119?ed=2560"
        }
      }
    },
    {
      "tag": "node_464",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "www.speedtest.net",
          "port": 2096,
          "users": [
            {
              "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_465",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_466",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mhmdamynsgry10.workers.dev",
          "path": "/eyJqdW5rIjoiUlk3Ynk2aHpLc2NlUyIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_467",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "188.114.96.0",
          "port": 2096,
          "users": [
            {
              "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_468",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_469",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mhmdamynsgry10.workers.dev",
          "path": "/eyJqdW5rIjoiWkdJa3RtY1dNdHgyVWM2IiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_470",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "188.114.97.0",
          "port": 2096,
          "users": [
            {
              "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_471",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "90ac9e9b-efef-4f9e-bb5e-6169abeeb7c8",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_472",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mhmdamynsgry10.workers.dev",
          "path": "/eyJqdW5rIjoiWFNvWXY3Y3RaZXdDIiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_473",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_474",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "full:mohammadamin.mohammadaminasgari-xd1387.workers.dev"
          ]
        }
      }
    },
    {
      "tag": "node_475",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://doh.opendns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_476",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "208.67.222.222",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_477",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_478",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "208.67.222.222",
          "domains": [
            "full:mohammadamin.mohammadaminasgari-xd1387.workers.dev"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_479",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_480",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_481",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_482",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "port": 80,
          "users": [
            {
              "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_483",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_484",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "path": "/eyJqdW5rIjoiampmYkszRmlHIiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_485",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_486",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "full:www.speedtest.net"
          ]
        }
      }
    },
    {
      "tag": "node_487",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://doh.opendns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_488",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "208.67.222.222",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_489",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_490",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "208.67.222.222",
          "domains": [
            "full:www.speedtest.net"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_491",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_492",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_493",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_494",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "www.speedtest.net",
          "port": 80,
          "users": [
            {
              "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_495",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_496",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "path": "/eyJqdW5rIjoiUVZDams0a3FGVyIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_497",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_498",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ]
        }
      }
    },
    {
      "tag": "node_499",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://doh.opendns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_500",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "208.67.222.222",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_501",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_502",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_503",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_504",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_505",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "188.114.96.0",
          "port": 80,
          "users": [
            {
              "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_506",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_507",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "path": "/eyJqdW5rIjoiWlpoM0htRVJSYTdlWHMwaSIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_508",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_509",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ]
        }
      }
    },
    {
      "tag": "node_510",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://doh.opendns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_511",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "208.67.222.222",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_512",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_513",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_514",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_515",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_516",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "188.114.97.0",
          "port": 80,
          "users": [
            {
              "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_517",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_518",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "path": "/eyJqdW5rIjoiNE1wT3FxN2VHMEoiLCJwcm90b2NvbCI6InZsIiwibW9kZSI6InByb3h5aXAiLCJwYW5lbElQcyI6W119?ed=2560"
        }
      }
    },
    {
      "tag": "node_519",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_520",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ]
        }
      }
    },
    {
      "tag": "node_521",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://doh.opendns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_522",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "208.67.222.222",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_523",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_524",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_525",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_526",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_527",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "[2a06:98c1:3121::]",
          "port": 80,
          "users": [
            {
              "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_528",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_529",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "path": "/eyJqdW5rIjoiUWJrMU1KalpITyIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_530",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_531",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ]
        }
      }
    },
    {
      "tag": "node_532",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://doh.opendns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_533",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "208.67.222.222",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_534",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_535",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_536",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_537",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_538",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "[2a06:98c1:3120::]",
          "port": 80,
          "users": [
            {
              "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_539",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_540",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "path": "/eyJqdW5rIjoiOXpOckVlNXdjNmFBdiIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_541",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_542",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "full:mohammadamin.mohammadaminasgari-xd1387.workers.dev"
          ]
        }
      }
    },
    {
      "tag": "node_543",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://doh.opendns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_544",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "208.67.222.222",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_545",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_546",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "208.67.222.222",
          "domains": [
            "full:mohammadamin.mohammadaminasgari-xd1387.workers.dev"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_547",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_548",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_549",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_550",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "port": 8080,
          "users": [
            {
              "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_551",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_552",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "path": "/eyJqdW5rIjoiTTJxcG9Dd1N2UmNrIiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_553",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_554",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "full:www.speedtest.net"
          ]
        }
      }
    },
    {
      "tag": "node_555",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://doh.opendns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_556",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "208.67.222.222",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_557",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_558",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "208.67.222.222",
          "domains": [
            "full:www.speedtest.net"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_559",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_560",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_561",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_562",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "www.speedtest.net",
          "port": 8080,
          "users": [
            {
              "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_563",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_564",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "path": "/eyJqdW5rIjoiWlEwUmlkWGhLQnYiLCJwcm90b2NvbCI6InZsIiwibW9kZSI6InByb3h5aXAiLCJwYW5lbElQcyI6W119?ed=2560"
        }
      }
    },
    {
      "tag": "node_565",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_566",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ]
        }
      }
    },
    {
      "tag": "node_567",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://doh.opendns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_568",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "208.67.222.222",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_569",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_570",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_571",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_572",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_573",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "188.114.96.0",
          "port": 8080,
          "users": [
            {
              "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_574",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_575",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "path": "/eyJqdW5rIjoia2dDRklmb0UiLCJwcm90b2NvbCI6InZsIiwibW9kZSI6InByb3h5aXAiLCJwYW5lbElQcyI6W119?ed=2560"
        }
      }
    },
    {
      "tag": "node_576",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_577",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ]
        }
      }
    },
    {
      "tag": "node_578",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://doh.opendns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_579",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "208.67.222.222",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_580",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_581",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_582",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_583",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_584",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "188.114.97.0",
          "port": 8080,
          "users": [
            {
              "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_585",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_586",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "path": "/eyJqdW5rIjoiRHZsUEhNUTZHMzU4RFdqIiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_587",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_588",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ]
        }
      }
    },
    {
      "tag": "node_589",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://doh.opendns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_590",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "208.67.222.222",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_591",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_592",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_593",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_594",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_595",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "[2a06:98c1:3121::]",
          "port": 8080,
          "users": [
            {
              "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_596",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_597",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "path": "/eyJqdW5rIjoiRDZzcktLdTJvb0giLCJwcm90b2NvbCI6InZsIiwibW9kZSI6InByb3h5aXAiLCJwYW5lbElQcyI6W119?ed=2560"
        }
      }
    },
    {
      "tag": "node_598",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_599",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ]
        }
      }
    },
    {
      "tag": "node_600",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://doh.opendns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_601",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "208.67.222.222",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_602",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_603",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_604",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_605",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_606",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "[2a06:98c1:3120::]",
          "port": 8080,
          "users": [
            {
              "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_607",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_608",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "path": "/eyJqdW5rIjoiazJjaHBlemxRQVhJIiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_609",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_610",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "full:mohammadamin.mohammadaminasgari-xd1387.workers.dev"
          ]
        }
      }
    },
    {
      "tag": "node_611",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://doh.opendns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_612",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "208.67.222.222",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_613",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_614",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "208.67.222.222",
          "domains": [
            "full:mohammadamin.mohammadaminasgari-xd1387.workers.dev"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_615",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_616",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_617",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_618",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "port": 8880,
          "users": [
            {
              "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_619",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_620",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "path": "/eyJqdW5rIjoiUE05TnJOeWoiLCJwcm90b2NvbCI6InZsIiwibW9kZSI6InByb3h5aXAiLCJwYW5lbElQcyI6W119?ed=2560"
        }
      }
    },
    {
      "tag": "node_621",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_622",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "full:www.speedtest.net"
          ]
        }
      }
    },
    {
      "tag": "node_623",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://doh.opendns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_624",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "208.67.222.222",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_625",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_626",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "208.67.222.222",
          "domains": [
            "full:www.speedtest.net"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_627",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_628",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_629",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_630",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "www.speedtest.net",
          "port": 8880,
          "users": [
            {
              "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_631",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_632",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "path": "/eyJqdW5rIjoidmFsOXZTenE4SVZaUFAiLCJwcm90b2NvbCI6InZsIiwibW9kZSI6InByb3h5aXAiLCJwYW5lbElQcyI6W119?ed=2560"
        }
      }
    },
    {
      "tag": "node_633",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_634",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ]
        }
      }
    },
    {
      "tag": "node_635",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://doh.opendns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_636",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "208.67.222.222",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_637",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_638",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_639",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_640",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_641",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "188.114.96.0",
          "port": 8880,
          "users": [
            {
              "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_642",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_643",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "path": "/eyJqdW5rIjoiaXFVT25Nc1JhNSIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_644",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_645",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ]
        }
      }
    },
    {
      "tag": "node_646",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://doh.opendns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_647",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "208.67.222.222",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_648",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_649",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_650",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_651",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_652",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "188.114.97.0",
          "port": 8880,
          "users": [
            {
              "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_653",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_654",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "path": "/eyJqdW5rIjoiUHF3RmVxN1hTTkFlNnIiLCJwcm90b2NvbCI6InZsIiwibW9kZSI6InByb3h5aXAiLCJwYW5lbElQcyI6W119?ed=2560"
        }
      }
    },
    {
      "tag": "node_655",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_656",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ]
        }
      }
    },
    {
      "tag": "node_657",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://doh.opendns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_658",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "208.67.222.222",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_659",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_660",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_661",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_662",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_663",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "[2a06:98c1:3121::]",
          "port": 8880,
          "users": [
            {
              "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_664",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_665",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "path": "/eyJqdW5rIjoicHpHVnhLZGM2dXh4SzZFbiIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_666",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_667",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ]
        }
      }
    },
    {
      "tag": "node_668",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://doh.opendns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_669",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "208.67.222.222",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_670",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_671",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_672",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_673",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_674",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "[2a06:98c1:3120::]",
          "port": 8880,
          "users": [
            {
              "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_675",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_676",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "path": "/eyJqdW5rIjoiYU5FQjRMZ01NYjRUOSIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_677",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_678",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "full:mohammadamin.mohammadaminasgari-xd1387.workers.dev"
          ]
        }
      }
    },
    {
      "tag": "node_679",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://doh.opendns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_680",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "208.67.222.222",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_681",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_682",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "208.67.222.222",
          "domains": [
            "full:mohammadamin.mohammadaminasgari-xd1387.workers.dev"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_683",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_684",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_685",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_686",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "port": 2052,
          "users": [
            {
              "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_687",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_688",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "path": "/eyJqdW5rIjoicnN3VDRWaXlucWF2IiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_689",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_690",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "full:www.speedtest.net"
          ]
        }
      }
    },
    {
      "tag": "node_691",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://doh.opendns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_692",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "208.67.222.222",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_693",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_694",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "208.67.222.222",
          "domains": [
            "full:www.speedtest.net"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_695",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_696",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_697",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_698",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "www.speedtest.net",
          "port": 2052,
          "users": [
            {
              "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_699",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_700",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "path": "/eyJqdW5rIjoibW5LcVY5QnluIiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_701",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_702",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ]
        }
      }
    },
    {
      "tag": "node_703",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://doh.opendns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_704",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "208.67.222.222",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_705",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_706",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_707",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_708",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_709",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "188.114.96.0",
          "port": 2052,
          "users": [
            {
              "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_710",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_711",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "path": "/eyJqdW5rIjoiR2xPUUxTYkpJIiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_712",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_713",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ]
        }
      }
    },
    {
      "tag": "node_714",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://doh.opendns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_715",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "208.67.222.222",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_716",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_717",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_718",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_719",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_720",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "188.114.97.0",
          "port": 2052,
          "users": [
            {
              "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_721",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_722",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "path": "/eyJqdW5rIjoiYWJUQklUSFJKRVVkMDJseiIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_723",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_724",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ]
        }
      }
    },
    {
      "tag": "node_725",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://doh.opendns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_726",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "208.67.222.222",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_727",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_728",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_729",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_730",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_731",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "[2a06:98c1:3121::]",
          "port": 2052,
          "users": [
            {
              "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_732",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_733",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "path": "/eyJqdW5rIjoiRkt2SXlEQzJHIiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_734",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_735",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ]
        }
      }
    },
    {
      "tag": "node_736",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://doh.opendns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_737",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "208.67.222.222",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_738",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_739",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_740",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_741",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_742",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "[2a06:98c1:3120::]",
          "port": 2052,
          "users": [
            {
              "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_743",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_744",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "path": "/eyJqdW5rIjoidERydTJ1a09sIiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_745",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_746",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "full:mohammadamin.mohammadaminasgari-xd1387.workers.dev"
          ]
        }
      }
    },
    {
      "tag": "node_747",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://doh.opendns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_748",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "208.67.222.222",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_749",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_750",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "208.67.222.222",
          "domains": [
            "full:mohammadamin.mohammadaminasgari-xd1387.workers.dev"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_751",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_752",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_753",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_754",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "port": 2082,
          "users": [
            {
              "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_755",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_756",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "path": "/eyJqdW5rIjoiY0JiM1ZFOEZHeHBwWnoiLCJwcm90b2NvbCI6InZsIiwibW9kZSI6InByb3h5aXAiLCJwYW5lbElQcyI6W119?ed=2560"
        }
      }
    },
    {
      "tag": "node_757",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_758",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "full:www.speedtest.net"
          ]
        }
      }
    },
    {
      "tag": "node_759",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://doh.opendns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_760",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "208.67.222.222",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_761",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_762",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "208.67.222.222",
          "domains": [
            "full:www.speedtest.net"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_763",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_764",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_765",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_766",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "www.speedtest.net",
          "port": 2082,
          "users": [
            {
              "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_767",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_768",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "path": "/eyJqdW5rIjoidGtuODhGVmFxQU1HdVlLRSIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_769",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_770",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ]
        }
      }
    },
    {
      "tag": "node_771",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://doh.opendns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_772",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "208.67.222.222",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_773",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_774",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_775",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_776",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_777",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "188.114.96.0",
          "port": 2082,
          "users": [
            {
              "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_778",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_779",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "path": "/eyJqdW5rIjoiSWMyd3hhMm5oRyIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_780",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_781",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ]
        }
      }
    },
    {
      "tag": "node_782",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://doh.opendns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_783",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "208.67.222.222",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_784",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_785",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_786",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_787",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_788",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "188.114.97.0",
          "port": 2082,
          "users": [
            {
              "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_789",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_790",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "path": "/eyJqdW5rIjoiNVE0c0xTMUk0NXZGS2RMIiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_791",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_792",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ]
        }
      }
    },
    {
      "tag": "node_793",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://doh.opendns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_794",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "208.67.222.222",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_795",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_796",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_797",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_798",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_799",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "[2a06:98c1:3121::]",
          "port": 2082,
          "users": [
            {
              "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_800",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_801",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "path": "/eyJqdW5rIjoiQnl1ZlljelZCbElWeE02aSIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_802",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_803",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ]
        }
      }
    },
    {
      "tag": "node_804",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://doh.opendns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_805",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "208.67.222.222",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_806",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_807",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_808",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_809",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_810",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "[2a06:98c1:3120::]",
          "port": 2082,
          "users": [
            {
              "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_811",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_812",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "path": "/eyJqdW5rIjoiVUJCc05tNHNOIiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_813",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_814",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "full:mohammadamin.mohammadaminasgari-xd1387.workers.dev"
          ]
        }
      }
    },
    {
      "tag": "node_815",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://doh.opendns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_816",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "208.67.222.222",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_817",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_818",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "208.67.222.222",
          "domains": [
            "full:mohammadamin.mohammadaminasgari-xd1387.workers.dev"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_819",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_820",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_821",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_822",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "port": 443,
          "users": [
            {
              "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_823",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_824",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "path": "/eyJqdW5rIjoiTVhua0kybUFZaW5NWGUiLCJwcm90b2NvbCI6InZsIiwibW9kZSI6InByb3h5aXAiLCJwYW5lbElQcyI6W119?ed=2560"
        }
      }
    },
    {
      "tag": "node_825",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_826",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "full:www.speedtest.net"
          ]
        }
      }
    },
    {
      "tag": "node_827",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://doh.opendns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_828",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "208.67.222.222",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_829",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_830",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "208.67.222.222",
          "domains": [
            "full:www.speedtest.net"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_831",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_832",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_833",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_834",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "www.speedtest.net",
          "port": 443,
          "users": [
            {
              "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_835",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_836",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "path": "/eyJqdW5rIjoiSTFtblhVTHFlY3BMIiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_837",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_838",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ]
        }
      }
    },
    {
      "tag": "node_839",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://doh.opendns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_840",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "208.67.222.222",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_841",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_842",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_843",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_844",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_845",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "188.114.96.0",
          "port": 443,
          "users": [
            {
              "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_846",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_847",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "path": "/eyJqdW5rIjoiVXhpMGp2UXE3STlrNkJlTSIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_848",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_849",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ]
        }
      }
    },
    {
      "tag": "node_850",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://doh.opendns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_851",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "208.67.222.222",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_852",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_853",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_854",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_855",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_856",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "188.114.97.0",
          "port": 443,
          "users": [
            {
              "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_857",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_858",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "path": "/eyJqdW5rIjoiWFFkVGhOWDJoSSIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_859",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_860",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ]
        }
      }
    },
    {
      "tag": "node_861",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://doh.opendns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_862",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "208.67.222.222",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_863",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_864",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_865",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_866",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_867",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "[2a06:98c1:3121::]",
          "port": 443,
          "users": [
            {
              "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_868",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_869",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "path": "/eyJqdW5rIjoidW9qTlV0WU1ZeFJvMEgiLCJwcm90b2NvbCI6InZsIiwibW9kZSI6InByb3h5aXAiLCJwYW5lbElQcyI6W119?ed=2560"
        }
      }
    },
    {
      "tag": "node_870",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_871",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ]
        }
      }
    },
    {
      "tag": "node_872",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://doh.opendns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_873",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "208.67.222.222",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_874",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_875",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_876",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_877",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_878",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "[2a06:98c1:3120::]",
          "port": 443,
          "users": [
            {
              "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_879",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_880",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "path": "/eyJqdW5rIjoiNEtVRkY4eVpFUHZNQ2JoQyIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_881",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_882",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "full:mohammadamin.mohammadaminasgari-xd1387.workers.dev"
          ]
        }
      }
    },
    {
      "tag": "node_883",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://doh.opendns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_884",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "208.67.222.222",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_885",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_886",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "208.67.222.222",
          "domains": [
            "full:mohammadamin.mohammadaminasgari-xd1387.workers.dev"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_887",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_888",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_889",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_890",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "port": 8443,
          "users": [
            {
              "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_891",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_892",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "path": "/eyJqdW5rIjoiWGZ2ZFRrQnciLCJwcm90b2NvbCI6InZsIiwibW9kZSI6InByb3h5aXAiLCJwYW5lbElQcyI6W119?ed=2560"
        }
      }
    },
    {
      "tag": "node_893",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_894",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "full:www.speedtest.net"
          ]
        }
      }
    },
    {
      "tag": "node_895",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://doh.opendns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_896",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "208.67.222.222",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_897",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_898",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "208.67.222.222",
          "domains": [
            "full:www.speedtest.net"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_899",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_900",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_901",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_902",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "www.speedtest.net",
          "port": 8443,
          "users": [
            {
              "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_903",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_904",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "path": "/eyJqdW5rIjoidGE4ZVVIVk12IiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_905",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_906",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ]
        }
      }
    },
    {
      "tag": "node_907",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://doh.opendns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_908",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "208.67.222.222",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_909",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_910",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_911",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_912",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_913",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "188.114.96.0",
          "port": 8443,
          "users": [
            {
              "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_914",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_915",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "path": "/eyJqdW5rIjoiMkxLaTRWUWpvd0wiLCJwcm90b2NvbCI6InZsIiwibW9kZSI6InByb3h5aXAiLCJwYW5lbElQcyI6W119?ed=2560"
        }
      }
    },
    {
      "tag": "node_916",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_917",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ]
        }
      }
    },
    {
      "tag": "node_918",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://doh.opendns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_919",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "208.67.222.222",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_920",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_921",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_922",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_923",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_924",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "188.114.97.0",
          "port": 8443,
          "users": [
            {
              "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_925",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_926",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "path": "/eyJqdW5rIjoiRDRoU2NMTjNoV0x0d2oiLCJwcm90b2NvbCI6InZsIiwibW9kZSI6InByb3h5aXAiLCJwYW5lbElQcyI6W119?ed=2560"
        }
      }
    },
    {
      "tag": "node_927",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_928",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ]
        }
      }
    },
    {
      "tag": "node_929",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://doh.opendns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_930",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "208.67.222.222",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_931",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_932",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_933",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_934",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_935",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "[2a06:98c1:3121::]",
          "port": 8443,
          "users": [
            {
              "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_936",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_937",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "path": "/eyJqdW5rIjoiWnM5eVZrSFJCZjAiLCJwcm90b2NvbCI6InZsIiwibW9kZSI6InByb3h5aXAiLCJwYW5lbElQcyI6W119?ed=2560"
        }
      }
    },
    {
      "tag": "node_938",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_939",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ]
        }
      }
    },
    {
      "tag": "node_940",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://doh.opendns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_941",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "208.67.222.222",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_942",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_943",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_944",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_945",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_946",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "[2a06:98c1:3120::]",
          "port": 8443,
          "users": [
            {
              "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_947",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_948",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "path": "/eyJqdW5rIjoiOGE5U3RZWGs1VmE0b2EiLCJwcm90b2NvbCI6InZsIiwibW9kZSI6InByb3h5aXAiLCJwYW5lbElQcyI6W119?ed=2560"
        }
      }
    },
    {
      "tag": "node_949",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_950",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "full:mohammadamin.mohammadaminasgari-xd1387.workers.dev"
          ]
        }
      }
    },
    {
      "tag": "node_951",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://doh.opendns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_952",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "208.67.222.222",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_953",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_954",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "208.67.222.222",
          "domains": [
            "full:mohammadamin.mohammadaminasgari-xd1387.workers.dev"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_955",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_956",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_957",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_958",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "port": 2096,
          "users": [
            {
              "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_959",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_960",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "path": "/eyJqdW5rIjoiTWJMMXpFeHppIiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_961",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_962",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "full:www.speedtest.net"
          ]
        }
      }
    },
    {
      "tag": "node_963",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://doh.opendns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_964",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "208.67.222.222",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_965",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_966",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "208.67.222.222",
          "domains": [
            "full:www.speedtest.net"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_967",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_968",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_969",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_970",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "www.speedtest.net",
          "port": 2096,
          "users": [
            {
              "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_971",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_972",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "path": "/eyJqdW5rIjoic0M5WHJRTzNKaFQiLCJwcm90b2NvbCI6InZsIiwibW9kZSI6InByb3h5aXAiLCJwYW5lbElQcyI6W119?ed=2560"
        }
      }
    },
    {
      "tag": "node_973",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_974",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ]
        }
      }
    },
    {
      "tag": "node_975",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://doh.opendns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_976",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "208.67.222.222",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_977",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_978",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_979",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_980",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_981",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "188.114.96.0",
          "port": 2096,
          "users": [
            {
              "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_982",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_983",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "path": "/eyJqdW5rIjoiQnV2NkhRcHBNc3YxZyIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_984",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_985",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ]
        }
      }
    },
    {
      "tag": "node_986",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://doh.opendns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_987",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "208.67.222.222",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_988",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_989",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_990",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_991",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_992",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "188.114.97.0",
          "port": 2096,
          "users": [
            {
              "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_993",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_994",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "path": "/eyJqdW5rIjoiYWhCV1lGSUNzTnF2aSIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_995",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_996",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ]
        }
      }
    },
    {
      "tag": "node_997",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://doh.opendns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_998",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "208.67.222.222",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_999",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1000",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_1001",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_1002",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_1003",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "[2a06:98c1:3121::]",
          "port": 2096,
          "users": [
            {
              "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1004",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1005",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "path": "/eyJqdW5rIjoiaGVPc2FId04iLCJwcm90b2NvbCI6InZsIiwibW9kZSI6InByb3h5aXAiLCJwYW5lbElQcyI6W119?ed=2560"
        }
      }
    },
    {
      "tag": "node_1006",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_1007",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ]
        }
      }
    },
    {
      "tag": "node_1008",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://doh.opendns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_1009",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "208.67.222.222",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1010",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1011",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_1012",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_1013",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_1014",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "[2a06:98c1:3120::]",
          "port": 2096,
          "users": [
            {
              "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1015",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1016",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "path": "/eyJqdW5rIjoiSGFlTzY2aml3eSIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_1017",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_1018",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "full:mohammadamin.mohammadaminasgari-xd1387.workers.dev",
            "full:www.speedtest.net"
          ]
        }
      }
    },
    {
      "tag": "node_1019",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://doh.opendns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_1020",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "208.67.222.222",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1021",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1022",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "208.67.222.222",
          "domains": [
            "full:mohammadamin.mohammadaminasgari-xd1387.workers.dev",
            "full:www.speedtest.net"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1023",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_1024",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_1025",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_1026",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "port": 80,
          "users": [
            {
              "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1027",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1028",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "path": "/eyJqdW5rIjoiampmYkszRmlHIiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_1029",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "www.speedtest.net",
          "port": 80,
          "users": [
            {
              "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1030",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1031",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "path": "/eyJqdW5rIjoiUVZDams0a3FGVyIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_1032",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "188.114.96.0",
          "port": 80,
          "users": [
            {
              "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1033",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1034",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "path": "/eyJqdW5rIjoiWlpoM0htRVJSYTdlWHMwaSIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_1035",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "188.114.97.0",
          "port": 80,
          "users": [
            {
              "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1036",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1037",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "path": "/eyJqdW5rIjoiNE1wT3FxN2VHMEoiLCJwcm90b2NvbCI6InZsIiwibW9kZSI6InByb3h5aXAiLCJwYW5lbElQcyI6W119?ed=2560"
        }
      }
    },
    {
      "tag": "node_1038",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "[2a06:98c1:3121::]",
          "port": 80,
          "users": [
            {
              "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1039",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1040",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "path": "/eyJqdW5rIjoiUWJrMU1KalpITyIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_1041",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "[2a06:98c1:3120::]",
          "port": 80,
          "users": [
            {
              "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1042",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1043",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "path": "/eyJqdW5rIjoiOXpOckVlNXdjNmFBdiIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_1044",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "port": 8080,
          "users": [
            {
              "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1045",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1046",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "path": "/eyJqdW5rIjoiTTJxcG9Dd1N2UmNrIiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_1047",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "www.speedtest.net",
          "port": 8080,
          "users": [
            {
              "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1048",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1049",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "path": "/eyJqdW5rIjoiWlEwUmlkWGhLQnYiLCJwcm90b2NvbCI6InZsIiwibW9kZSI6InByb3h5aXAiLCJwYW5lbElQcyI6W119?ed=2560"
        }
      }
    },
    {
      "tag": "node_1050",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "188.114.96.0",
          "port": 8080,
          "users": [
            {
              "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1051",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1052",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "path": "/eyJqdW5rIjoia2dDRklmb0UiLCJwcm90b2NvbCI6InZsIiwibW9kZSI6InByb3h5aXAiLCJwYW5lbElQcyI6W119?ed=2560"
        }
      }
    },
    {
      "tag": "node_1053",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "188.114.97.0",
          "port": 8080,
          "users": [
            {
              "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1054",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1055",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "path": "/eyJqdW5rIjoiRHZsUEhNUTZHMzU4RFdqIiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_1056",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "[2a06:98c1:3121::]",
          "port": 8080,
          "users": [
            {
              "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1057",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1058",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "path": "/eyJqdW5rIjoiRDZzcktLdTJvb0giLCJwcm90b2NvbCI6InZsIiwibW9kZSI6InByb3h5aXAiLCJwYW5lbElQcyI6W119?ed=2560"
        }
      }
    },
    {
      "tag": "node_1059",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "[2a06:98c1:3120::]",
          "port": 8080,
          "users": [
            {
              "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1060",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1061",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "path": "/eyJqdW5rIjoiazJjaHBlemxRQVhJIiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_1062",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "port": 8880,
          "users": [
            {
              "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1063",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1064",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "path": "/eyJqdW5rIjoiUE05TnJOeWoiLCJwcm90b2NvbCI6InZsIiwibW9kZSI6InByb3h5aXAiLCJwYW5lbElQcyI6W119?ed=2560"
        }
      }
    },
    {
      "tag": "node_1065",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "www.speedtest.net",
          "port": 8880,
          "users": [
            {
              "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1066",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1067",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "path": "/eyJqdW5rIjoidmFsOXZTenE4SVZaUFAiLCJwcm90b2NvbCI6InZsIiwibW9kZSI6InByb3h5aXAiLCJwYW5lbElQcyI6W119?ed=2560"
        }
      }
    },
    {
      "tag": "node_1068",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "188.114.96.0",
          "port": 8880,
          "users": [
            {
              "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1069",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1070",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "path": "/eyJqdW5rIjoiaXFVT25Nc1JhNSIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_1071",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "188.114.97.0",
          "port": 8880,
          "users": [
            {
              "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1072",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1073",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "path": "/eyJqdW5rIjoiUHF3RmVxN1hTTkFlNnIiLCJwcm90b2NvbCI6InZsIiwibW9kZSI6InByb3h5aXAiLCJwYW5lbElQcyI6W119?ed=2560"
        }
      }
    },
    {
      "tag": "node_1074",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "[2a06:98c1:3121::]",
          "port": 8880,
          "users": [
            {
              "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1075",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1076",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "path": "/eyJqdW5rIjoicHpHVnhLZGM2dXh4SzZFbiIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_1077",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "[2a06:98c1:3120::]",
          "port": 8880,
          "users": [
            {
              "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1078",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1079",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "path": "/eyJqdW5rIjoiYU5FQjRMZ01NYjRUOSIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_1080",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "port": 2052,
          "users": [
            {
              "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1081",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1082",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "path": "/eyJqdW5rIjoicnN3VDRWaXlucWF2IiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_1083",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "www.speedtest.net",
          "port": 2052,
          "users": [
            {
              "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1084",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1085",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "path": "/eyJqdW5rIjoibW5LcVY5QnluIiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_1086",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "188.114.96.0",
          "port": 2052,
          "users": [
            {
              "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1087",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1088",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "path": "/eyJqdW5rIjoiR2xPUUxTYkpJIiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_1089",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "188.114.97.0",
          "port": 2052,
          "users": [
            {
              "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1090",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1091",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "path": "/eyJqdW5rIjoiYWJUQklUSFJKRVVkMDJseiIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_1092",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "[2a06:98c1:3121::]",
          "port": 2052,
          "users": [
            {
              "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1093",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1094",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "path": "/eyJqdW5rIjoiRkt2SXlEQzJHIiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_1095",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "[2a06:98c1:3120::]",
          "port": 2052,
          "users": [
            {
              "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1096",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1097",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "path": "/eyJqdW5rIjoidERydTJ1a09sIiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_1098",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "port": 2082,
          "users": [
            {
              "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1099",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1100",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "path": "/eyJqdW5rIjoiY0JiM1ZFOEZHeHBwWnoiLCJwcm90b2NvbCI6InZsIiwibW9kZSI6InByb3h5aXAiLCJwYW5lbElQcyI6W119?ed=2560"
        }
      }
    },
    {
      "tag": "node_1101",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "www.speedtest.net",
          "port": 2082,
          "users": [
            {
              "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1102",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1103",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "path": "/eyJqdW5rIjoidGtuODhGVmFxQU1HdVlLRSIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_1104",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "188.114.96.0",
          "port": 2082,
          "users": [
            {
              "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1105",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1106",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "path": "/eyJqdW5rIjoiSWMyd3hhMm5oRyIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_1107",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "188.114.97.0",
          "port": 2082,
          "users": [
            {
              "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1108",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1109",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "path": "/eyJqdW5rIjoiNVE0c0xTMUk0NXZGS2RMIiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_1110",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "[2a06:98c1:3121::]",
          "port": 2082,
          "users": [
            {
              "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1111",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1112",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "path": "/eyJqdW5rIjoiQnl1ZlljelZCbElWeE02aSIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_1113",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "[2a06:98c1:3120::]",
          "port": 2082,
          "users": [
            {
              "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1114",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1115",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "path": "/eyJqdW5rIjoiVUJCc05tNHNOIiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_1116",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "port": 443,
          "users": [
            {
              "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1117",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1118",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "path": "/eyJqdW5rIjoiTVhua0kybUFZaW5NWGUiLCJwcm90b2NvbCI6InZsIiwibW9kZSI6InByb3h5aXAiLCJwYW5lbElQcyI6W119?ed=2560"
        }
      }
    },
    {
      "tag": "node_1119",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "www.speedtest.net",
          "port": 443,
          "users": [
            {
              "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1120",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1121",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "path": "/eyJqdW5rIjoiSTFtblhVTHFlY3BMIiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_1122",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "188.114.96.0",
          "port": 443,
          "users": [
            {
              "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1123",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1124",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "path": "/eyJqdW5rIjoiVXhpMGp2UXE3STlrNkJlTSIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_1125",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "188.114.97.0",
          "port": 443,
          "users": [
            {
              "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1126",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1127",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "path": "/eyJqdW5rIjoiWFFkVGhOWDJoSSIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_1128",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "[2a06:98c1:3121::]",
          "port": 443,
          "users": [
            {
              "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1129",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1130",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "path": "/eyJqdW5rIjoidW9qTlV0WU1ZeFJvMEgiLCJwcm90b2NvbCI6InZsIiwibW9kZSI6InByb3h5aXAiLCJwYW5lbElQcyI6W119?ed=2560"
        }
      }
    },
    {
      "tag": "node_1131",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "[2a06:98c1:3120::]",
          "port": 443,
          "users": [
            {
              "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1132",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1133",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "path": "/eyJqdW5rIjoiNEtVRkY4eVpFUHZNQ2JoQyIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_1134",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "port": 8443,
          "users": [
            {
              "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1135",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1136",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "path": "/eyJqdW5rIjoiWGZ2ZFRrQnciLCJwcm90b2NvbCI6InZsIiwibW9kZSI6InByb3h5aXAiLCJwYW5lbElQcyI6W119?ed=2560"
        }
      }
    },
    {
      "tag": "node_1137",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "www.speedtest.net",
          "port": 8443,
          "users": [
            {
              "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1138",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1139",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "path": "/eyJqdW5rIjoidGE4ZVVIVk12IiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_1140",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "188.114.96.0",
          "port": 8443,
          "users": [
            {
              "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1141",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1142",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "path": "/eyJqdW5rIjoiMkxLaTRWUWpvd0wiLCJwcm90b2NvbCI6InZsIiwibW9kZSI6InByb3h5aXAiLCJwYW5lbElQcyI6W119?ed=2560"
        }
      }
    },
    {
      "tag": "node_1143",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "188.114.97.0",
          "port": 8443,
          "users": [
            {
              "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1144",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1145",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "path": "/eyJqdW5rIjoiRDRoU2NMTjNoV0x0d2oiLCJwcm90b2NvbCI6InZsIiwibW9kZSI6InByb3h5aXAiLCJwYW5lbElQcyI6W119?ed=2560"
        }
      }
    },
    {
      "tag": "node_1146",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "[2a06:98c1:3121::]",
          "port": 8443,
          "users": [
            {
              "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1147",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1148",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "path": "/eyJqdW5rIjoiWnM5eVZrSFJCZjAiLCJwcm90b2NvbCI6InZsIiwibW9kZSI6InByb3h5aXAiLCJwYW5lbElQcyI6W119?ed=2560"
        }
      }
    },
    {
      "tag": "node_1149",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "[2a06:98c1:3120::]",
          "port": 8443,
          "users": [
            {
              "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1150",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1151",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "path": "/eyJqdW5rIjoiOGE5U3RZWGs1VmE0b2EiLCJwcm90b2NvbCI6InZsIiwibW9kZSI6InByb3h5aXAiLCJwYW5lbElQcyI6W119?ed=2560"
        }
      }
    },
    {
      "tag": "node_1152",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "port": 2096,
          "users": [
            {
              "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1153",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1154",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "path": "/eyJqdW5rIjoiTWJMMXpFeHppIiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_1155",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "www.speedtest.net",
          "port": 2096,
          "users": [
            {
              "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1156",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1157",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "path": "/eyJqdW5rIjoic0M5WHJRTzNKaFQiLCJwcm90b2NvbCI6InZsIiwibW9kZSI6InByb3h5aXAiLCJwYW5lbElQcyI6W119?ed=2560"
        }
      }
    },
    {
      "tag": "node_1158",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "188.114.96.0",
          "port": 2096,
          "users": [
            {
              "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1159",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1160",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "path": "/eyJqdW5rIjoiQnV2NkhRcHBNc3YxZyIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_1161",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "188.114.97.0",
          "port": 2096,
          "users": [
            {
              "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1162",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1163",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "path": "/eyJqdW5rIjoiYWhCV1lGSUNzTnF2aSIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_1164",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "[2a06:98c1:3121::]",
          "port": 2096,
          "users": [
            {
              "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1165",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1166",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "path": "/eyJqdW5rIjoiaGVPc2FId04iLCJwcm90b2NvbCI6InZsIiwibW9kZSI6InByb3h5aXAiLCJwYW5lbElQcyI6W119?ed=2560"
        }
      }
    },
    {
      "tag": "node_1167",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "[2a06:98c1:3120::]",
          "port": 2096,
          "users": [
            {
              "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1168",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "47cee725-74b3-4b0d-9e94-f1adbb5efec3",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1169",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari-xd1387.workers.dev",
          "path": "/eyJqdW5rIjoiSGFlTzY2aml3eSIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_1170",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_1171",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "full:mohammadamin.mohammadaminasgari2008.workers.dev"
          ]
        }
      }
    },
    {
      "tag": "node_1172",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://dns.quad9.net/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_1173",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "9.9.9.9",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1174",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1175",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "9.9.9.9",
          "domains": [
            "full:mohammadamin.mohammadaminasgari2008.workers.dev"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1176",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_1177",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_1178",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_1179",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "mohammadamin.mohammadaminasgari2008.workers.dev",
          "port": 80,
          "users": [
            {
              "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1180",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1181",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari2008.workers.dev",
          "path": "/eyJqdW5rIjoiSGs4RERZQ3JPZCIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_1182",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_1183",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "full:www.speedtest.net"
          ]
        }
      }
    },
    {
      "tag": "node_1184",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://dns.quad9.net/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_1185",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "9.9.9.9",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1186",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1187",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "9.9.9.9",
          "domains": [
            "full:www.speedtest.net"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1188",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_1189",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_1190",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_1191",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "www.speedtest.net",
          "port": 80,
          "users": [
            {
              "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1192",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1193",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari2008.workers.dev",
          "path": "/eyJqdW5rIjoiYzY2anBlVjEiLCJwcm90b2NvbCI6InZsIiwibW9kZSI6InByb3h5aXAiLCJwYW5lbElQcyI6W119?ed=2560"
        }
      }
    },
    {
      "tag": "node_1194",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_1195",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker"
          ]
        }
      }
    },
    {
      "tag": "node_1196",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://dns.quad9.net/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_1197",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "9.9.9.9",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1198",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1199",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_1200",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_1201",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_1202",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "188.114.97.3",
          "port": 80,
          "users": [
            {
              "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1203",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1204",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari2008.workers.dev",
          "path": "/eyJqdW5rIjoiMUZIRVBaSFRLMSIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_1205",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_1206",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker"
          ]
        }
      }
    },
    {
      "tag": "node_1207",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://dns.quad9.net/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_1208",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "9.9.9.9",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1209",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1210",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_1211",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_1212",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_1213",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "188.114.96.3",
          "port": 80,
          "users": [
            {
              "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1214",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1215",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari2008.workers.dev",
          "path": "/eyJqdW5rIjoib0N3YklxN1BxNjIzVnZKIiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_1216",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_1217",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "full:mohammadamin.mohammadaminasgari2008.workers.dev"
          ]
        }
      }
    },
    {
      "tag": "node_1218",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://dns.quad9.net/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_1219",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "9.9.9.9",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1220",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1221",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "9.9.9.9",
          "domains": [
            "full:mohammadamin.mohammadaminasgari2008.workers.dev"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1222",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_1223",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_1224",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_1225",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "mohammadamin.mohammadaminasgari2008.workers.dev",
          "port": 8080,
          "users": [
            {
              "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1226",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1227",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari2008.workers.dev",
          "path": "/eyJqdW5rIjoiQWxCZEJQSTNTIiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_1228",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_1229",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "full:www.speedtest.net"
          ]
        }
      }
    },
    {
      "tag": "node_1230",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://dns.quad9.net/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_1231",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "9.9.9.9",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1232",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1233",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "9.9.9.9",
          "domains": [
            "full:www.speedtest.net"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1234",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_1235",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_1236",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_1237",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "www.speedtest.net",
          "port": 8080,
          "users": [
            {
              "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1238",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1239",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari2008.workers.dev",
          "path": "/eyJqdW5rIjoiaWduMXBlNXNMIiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_1240",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_1241",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker"
          ]
        }
      }
    },
    {
      "tag": "node_1242",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://dns.quad9.net/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_1243",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "9.9.9.9",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1244",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1245",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_1246",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_1247",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_1248",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "188.114.97.3",
          "port": 8080,
          "users": [
            {
              "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1249",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1250",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari2008.workers.dev",
          "path": "/eyJqdW5rIjoiNTZ2ODMxdnhkVXpvRDV6IiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_1251",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_1252",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker"
          ]
        }
      }
    },
    {
      "tag": "node_1253",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://dns.quad9.net/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_1254",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "9.9.9.9",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1255",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1256",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_1257",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_1258",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_1259",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "188.114.96.3",
          "port": 8080,
          "users": [
            {
              "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1260",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1261",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari2008.workers.dev",
          "path": "/eyJqdW5rIjoiTEJkWE5aVFdiSWhlRXJCIiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_1262",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_1263",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "full:mohammadamin.mohammadaminasgari2008.workers.dev"
          ]
        }
      }
    },
    {
      "tag": "node_1264",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://dns.quad9.net/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_1265",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "9.9.9.9",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1266",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1267",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "9.9.9.9",
          "domains": [
            "full:mohammadamin.mohammadaminasgari2008.workers.dev"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1268",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_1269",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_1270",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_1271",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "mohammadamin.mohammadaminasgari2008.workers.dev",
          "port": 8880,
          "users": [
            {
              "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1272",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1273",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari2008.workers.dev",
          "path": "/eyJqdW5rIjoiYkpFZGFZSTZpIiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_1274",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_1275",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "full:www.speedtest.net"
          ]
        }
      }
    },
    {
      "tag": "node_1276",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://dns.quad9.net/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_1277",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "9.9.9.9",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1278",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1279",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "9.9.9.9",
          "domains": [
            "full:www.speedtest.net"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1280",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_1281",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_1282",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_1283",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "www.speedtest.net",
          "port": 8880,
          "users": [
            {
              "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1284",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1285",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari2008.workers.dev",
          "path": "/eyJqdW5rIjoiZmpQZ0h6RU4iLCJwcm90b2NvbCI6InZsIiwibW9kZSI6InByb3h5aXAiLCJwYW5lbElQcyI6W119?ed=2560"
        }
      }
    },
    {
      "tag": "node_1286",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_1287",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker"
          ]
        }
      }
    },
    {
      "tag": "node_1288",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://dns.quad9.net/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_1289",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "9.9.9.9",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1290",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1291",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_1292",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_1293",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_1294",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "188.114.97.3",
          "port": 8880,
          "users": [
            {
              "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1295",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1296",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari2008.workers.dev",
          "path": "/eyJqdW5rIjoiaG5zV2pmdkE4Nk1KMWYiLCJwcm90b2NvbCI6InZsIiwibW9kZSI6InByb3h5aXAiLCJwYW5lbElQcyI6W119?ed=2560"
        }
      }
    },
    {
      "tag": "node_1297",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_1298",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker"
          ]
        }
      }
    },
    {
      "tag": "node_1299",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://dns.quad9.net/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_1300",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "9.9.9.9",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1301",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1302",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_1303",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_1304",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_1305",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "188.114.96.3",
          "port": 8880,
          "users": [
            {
              "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1306",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1307",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari2008.workers.dev",
          "path": "/eyJqdW5rIjoiTlhBNXZSOGo4cCIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_1308",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_1309",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "full:mohammadamin.mohammadaminasgari2008.workers.dev"
          ]
        }
      }
    },
    {
      "tag": "node_1310",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://dns.quad9.net/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_1311",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "9.9.9.9",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1312",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1313",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "9.9.9.9",
          "domains": [
            "full:mohammadamin.mohammadaminasgari2008.workers.dev"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1314",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_1315",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_1316",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_1317",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "mohammadamin.mohammadaminasgari2008.workers.dev",
          "port": 2052,
          "users": [
            {
              "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1318",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1319",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari2008.workers.dev",
          "path": "/eyJqdW5rIjoiUmI1VHBCVHVBN0FGbTlkIiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_1320",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_1321",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "full:www.speedtest.net"
          ]
        }
      }
    },
    {
      "tag": "node_1322",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://dns.quad9.net/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_1323",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "9.9.9.9",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1324",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1325",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "9.9.9.9",
          "domains": [
            "full:www.speedtest.net"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1326",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_1327",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_1328",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_1329",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "www.speedtest.net",
          "port": 2052,
          "users": [
            {
              "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1330",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1331",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari2008.workers.dev",
          "path": "/eyJqdW5rIjoicE96d1ZIOVZscTUwM2giLCJwcm90b2NvbCI6InZsIiwibW9kZSI6InByb3h5aXAiLCJwYW5lbElQcyI6W119?ed=2560"
        }
      }
    },
    {
      "tag": "node_1332",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_1333",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker"
          ]
        }
      }
    },
    {
      "tag": "node_1334",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://dns.quad9.net/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_1335",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "9.9.9.9",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1336",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1337",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_1338",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_1339",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_1340",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "188.114.97.3",
          "port": 2052,
          "users": [
            {
              "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1341",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1342",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari2008.workers.dev",
          "path": "/eyJqdW5rIjoiOGVyWTVNRUFxIiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_1343",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_1344",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker"
          ]
        }
      }
    },
    {
      "tag": "node_1345",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://dns.quad9.net/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_1346",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "9.9.9.9",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1347",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1348",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_1349",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_1350",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_1351",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "188.114.96.3",
          "port": 2052,
          "users": [
            {
              "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1352",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1353",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari2008.workers.dev",
          "path": "/eyJqdW5rIjoiWFhzTllRVnUiLCJwcm90b2NvbCI6InZsIiwibW9kZSI6InByb3h5aXAiLCJwYW5lbElQcyI6W119?ed=2560"
        }
      }
    },
    {
      "tag": "node_1354",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_1355",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "full:mohammadamin.mohammadaminasgari2008.workers.dev"
          ]
        }
      }
    },
    {
      "tag": "node_1356",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://dns.quad9.net/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_1357",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "9.9.9.9",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1358",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1359",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "9.9.9.9",
          "domains": [
            "full:mohammadamin.mohammadaminasgari2008.workers.dev"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1360",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_1361",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_1362",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_1363",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "mohammadamin.mohammadaminasgari2008.workers.dev",
          "port": 2082,
          "users": [
            {
              "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1364",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1365",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari2008.workers.dev",
          "path": "/eyJqdW5rIjoiaXBzTXhMd0lrdUwiLCJwcm90b2NvbCI6InZsIiwibW9kZSI6InByb3h5aXAiLCJwYW5lbElQcyI6W119?ed=2560"
        }
      }
    },
    {
      "tag": "node_1366",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_1367",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "full:www.speedtest.net"
          ]
        }
      }
    },
    {
      "tag": "node_1368",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://dns.quad9.net/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_1369",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "9.9.9.9",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1370",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1371",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "9.9.9.9",
          "domains": [
            "full:www.speedtest.net"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1372",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_1373",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_1374",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_1375",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "www.speedtest.net",
          "port": 2082,
          "users": [
            {
              "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1376",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1377",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari2008.workers.dev",
          "path": "/eyJqdW5rIjoiOTZJejllVkdDNkZpME5pRCIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_1378",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_1379",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker"
          ]
        }
      }
    },
    {
      "tag": "node_1380",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://dns.quad9.net/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_1381",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "9.9.9.9",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1382",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1383",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_1384",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_1385",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_1386",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "188.114.97.3",
          "port": 2082,
          "users": [
            {
              "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1387",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1388",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari2008.workers.dev",
          "path": "/eyJqdW5rIjoiUlI2OU1ndnJVZEsiLCJwcm90b2NvbCI6InZsIiwibW9kZSI6InByb3h5aXAiLCJwYW5lbElQcyI6W119?ed=2560"
        }
      }
    },
    {
      "tag": "node_1389",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_1390",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker"
          ]
        }
      }
    },
    {
      "tag": "node_1391",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://dns.quad9.net/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_1392",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "9.9.9.9",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1393",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1394",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_1395",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_1396",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_1397",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "188.114.96.3",
          "port": 2082,
          "users": [
            {
              "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1398",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1399",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari2008.workers.dev",
          "path": "/eyJqdW5rIjoiMGxMYkJDcW5tR1laIiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_1400",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_1401",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "full:mohammadamin.mohammadaminasgari2008.workers.dev"
          ]
        }
      }
    },
    {
      "tag": "node_1402",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://dns.quad9.net/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_1403",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "9.9.9.9",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1404",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1405",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "9.9.9.9",
          "domains": [
            "full:mohammadamin.mohammadaminasgari2008.workers.dev"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1406",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_1407",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_1408",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_1409",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "mohammadamin.mohammadaminasgari2008.workers.dev",
          "port": 443,
          "users": [
            {
              "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1410",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1411",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari2008.workers.dev",
          "path": "/eyJqdW5rIjoiUGZPc1JwcTBOZ2xlZU00NiIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_1412",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_1413",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "full:www.speedtest.net"
          ]
        }
      }
    },
    {
      "tag": "node_1414",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://dns.quad9.net/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_1415",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "9.9.9.9",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1416",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1417",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "9.9.9.9",
          "domains": [
            "full:www.speedtest.net"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1418",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_1419",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_1420",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_1421",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "www.speedtest.net",
          "port": 443,
          "users": [
            {
              "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1422",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1423",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari2008.workers.dev",
          "path": "/eyJqdW5rIjoiNEV2MEJCOHNXQTAiLCJwcm90b2NvbCI6InZsIiwibW9kZSI6InByb3h5aXAiLCJwYW5lbElQcyI6W119?ed=2560"
        }
      }
    },
    {
      "tag": "node_1424",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_1425",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker"
          ]
        }
      }
    },
    {
      "tag": "node_1426",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://dns.quad9.net/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_1427",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "9.9.9.9",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1428",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1429",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_1430",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_1431",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_1432",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "188.114.97.3",
          "port": 443,
          "users": [
            {
              "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1433",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1434",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari2008.workers.dev",
          "path": "/eyJqdW5rIjoic1JFTnNaU01xdUdFTHA4diIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_1435",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_1436",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker"
          ]
        }
      }
    },
    {
      "tag": "node_1437",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://dns.quad9.net/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_1438",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "9.9.9.9",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1439",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1440",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_1441",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_1442",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_1443",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "188.114.96.3",
          "port": 443,
          "users": [
            {
              "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1444",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1445",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari2008.workers.dev",
          "path": "/eyJqdW5rIjoidUJPRXV5YWRkSHNvYmhSViIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_1446",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_1447",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "full:mohammadamin.mohammadaminasgari2008.workers.dev"
          ]
        }
      }
    },
    {
      "tag": "node_1448",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://dns.quad9.net/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_1449",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "9.9.9.9",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1450",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1451",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "9.9.9.9",
          "domains": [
            "full:mohammadamin.mohammadaminasgari2008.workers.dev"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1452",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_1453",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_1454",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_1455",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "mohammadamin.mohammadaminasgari2008.workers.dev",
          "port": 8443,
          "users": [
            {
              "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1456",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1457",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari2008.workers.dev",
          "path": "/eyJqdW5rIjoiY0R3bk9uMXJjT21LSmpKUyIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_1458",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_1459",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "full:www.speedtest.net"
          ]
        }
      }
    },
    {
      "tag": "node_1460",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://dns.quad9.net/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_1461",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "9.9.9.9",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1462",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1463",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "9.9.9.9",
          "domains": [
            "full:www.speedtest.net"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1464",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_1465",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_1466",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_1467",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "www.speedtest.net",
          "port": 8443,
          "users": [
            {
              "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1468",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1469",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari2008.workers.dev",
          "path": "/eyJqdW5rIjoic1plSWxVSDc0bE83IiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_1470",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_1471",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker"
          ]
        }
      }
    },
    {
      "tag": "node_1472",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://dns.quad9.net/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_1473",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "9.9.9.9",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1474",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1475",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_1476",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_1477",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_1478",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "188.114.97.3",
          "port": 8443,
          "users": [
            {
              "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1479",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1480",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari2008.workers.dev",
          "path": "/eyJqdW5rIjoiQWRwQ3Q1SjZmRkJ3IiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_1481",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_1482",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker"
          ]
        }
      }
    },
    {
      "tag": "node_1483",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://dns.quad9.net/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_1484",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "9.9.9.9",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1485",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1486",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_1487",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_1488",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_1489",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "188.114.96.3",
          "port": 8443,
          "users": [
            {
              "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1490",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1491",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari2008.workers.dev",
          "path": "/eyJqdW5rIjoid1A1UHNPWHdoVUJnNXdjeiIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_1492",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_1493",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "full:mohammadamin.mohammadaminasgari2008.workers.dev"
          ]
        }
      }
    },
    {
      "tag": "node_1494",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://dns.quad9.net/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_1495",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "9.9.9.9",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1496",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1497",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "9.9.9.9",
          "domains": [
            "full:mohammadamin.mohammadaminasgari2008.workers.dev"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1498",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_1499",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_1500",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_1501",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "mohammadamin.mohammadaminasgari2008.workers.dev",
          "port": 2096,
          "users": [
            {
              "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1502",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1503",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari2008.workers.dev",
          "path": "/eyJqdW5rIjoic1NuRjhPUjU5IiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_1504",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_1505",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "full:www.speedtest.net"
          ]
        }
      }
    },
    {
      "tag": "node_1506",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://dns.quad9.net/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_1507",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "9.9.9.9",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1508",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1509",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "9.9.9.9",
          "domains": [
            "full:www.speedtest.net"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1510",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_1511",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_1512",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_1513",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "www.speedtest.net",
          "port": 2096,
          "users": [
            {
              "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1514",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1515",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari2008.workers.dev",
          "path": "/eyJqdW5rIjoiZkxFdFpuSEk3IiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_1516",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_1517",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker"
          ]
        }
      }
    },
    {
      "tag": "node_1518",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://dns.quad9.net/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_1519",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "9.9.9.9",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1520",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1521",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_1522",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_1523",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_1524",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "188.114.97.3",
          "port": 2096,
          "users": [
            {
              "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1525",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1526",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari2008.workers.dev",
          "path": "/eyJqdW5rIjoiSDlHVTFkM1o4ZlBZRSIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_1527",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_1528",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker"
          ]
        }
      }
    },
    {
      "tag": "node_1529",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://dns.quad9.net/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_1530",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "9.9.9.9",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1531",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1532",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_1533",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_1534",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_1535",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "188.114.96.3",
          "port": 2096,
          "users": [
            {
              "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1536",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1537",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari2008.workers.dev",
          "path": "/eyJqdW5rIjoiR1BsRFo5MHliciIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_1538",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_1539",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "full:mohammadamin.mohammadaminasgari2008.workers.dev",
            "full:www.speedtest.net"
          ]
        }
      }
    },
    {
      "tag": "node_1540",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://dns.quad9.net/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_1541",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "9.9.9.9",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1542",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1543",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "9.9.9.9",
          "domains": [
            "full:mohammadamin.mohammadaminasgari2008.workers.dev",
            "full:www.speedtest.net"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1544",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_1545",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_1546",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_1547",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "mohammadamin.mohammadaminasgari2008.workers.dev",
          "port": 80,
          "users": [
            {
              "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1548",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1549",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari2008.workers.dev",
          "path": "/eyJqdW5rIjoiSGs4RERZQ3JPZCIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_1550",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "www.speedtest.net",
          "port": 80,
          "users": [
            {
              "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1551",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1552",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari2008.workers.dev",
          "path": "/eyJqdW5rIjoiYzY2anBlVjEiLCJwcm90b2NvbCI6InZsIiwibW9kZSI6InByb3h5aXAiLCJwYW5lbElQcyI6W119?ed=2560"
        }
      }
    },
    {
      "tag": "node_1553",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "188.114.97.3",
          "port": 80,
          "users": [
            {
              "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1554",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1555",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari2008.workers.dev",
          "path": "/eyJqdW5rIjoiMUZIRVBaSFRLMSIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_1556",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "188.114.96.3",
          "port": 80,
          "users": [
            {
              "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1557",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1558",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari2008.workers.dev",
          "path": "/eyJqdW5rIjoib0N3YklxN1BxNjIzVnZKIiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_1559",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "mohammadamin.mohammadaminasgari2008.workers.dev",
          "port": 8080,
          "users": [
            {
              "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1560",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1561",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari2008.workers.dev",
          "path": "/eyJqdW5rIjoiQWxCZEJQSTNTIiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_1562",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "www.speedtest.net",
          "port": 8080,
          "users": [
            {
              "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1563",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1564",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari2008.workers.dev",
          "path": "/eyJqdW5rIjoiaWduMXBlNXNMIiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_1565",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "188.114.97.3",
          "port": 8080,
          "users": [
            {
              "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1566",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1567",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari2008.workers.dev",
          "path": "/eyJqdW5rIjoiNTZ2ODMxdnhkVXpvRDV6IiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_1568",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "188.114.96.3",
          "port": 8080,
          "users": [
            {
              "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1569",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1570",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari2008.workers.dev",
          "path": "/eyJqdW5rIjoiTEJkWE5aVFdiSWhlRXJCIiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_1571",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "mohammadamin.mohammadaminasgari2008.workers.dev",
          "port": 8880,
          "users": [
            {
              "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1572",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1573",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari2008.workers.dev",
          "path": "/eyJqdW5rIjoiYkpFZGFZSTZpIiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_1574",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "www.speedtest.net",
          "port": 8880,
          "users": [
            {
              "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1575",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1576",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari2008.workers.dev",
          "path": "/eyJqdW5rIjoiZmpQZ0h6RU4iLCJwcm90b2NvbCI6InZsIiwibW9kZSI6InByb3h5aXAiLCJwYW5lbElQcyI6W119?ed=2560"
        }
      }
    },
    {
      "tag": "node_1577",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "188.114.97.3",
          "port": 8880,
          "users": [
            {
              "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1578",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1579",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari2008.workers.dev",
          "path": "/eyJqdW5rIjoiaG5zV2pmdkE4Nk1KMWYiLCJwcm90b2NvbCI6InZsIiwibW9kZSI6InByb3h5aXAiLCJwYW5lbElQcyI6W119?ed=2560"
        }
      }
    },
    {
      "tag": "node_1580",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "188.114.96.3",
          "port": 8880,
          "users": [
            {
              "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1581",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1582",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari2008.workers.dev",
          "path": "/eyJqdW5rIjoiTlhBNXZSOGo4cCIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_1583",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "mohammadamin.mohammadaminasgari2008.workers.dev",
          "port": 2052,
          "users": [
            {
              "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1584",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1585",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari2008.workers.dev",
          "path": "/eyJqdW5rIjoiUmI1VHBCVHVBN0FGbTlkIiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_1586",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "www.speedtest.net",
          "port": 2052,
          "users": [
            {
              "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1587",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1588",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari2008.workers.dev",
          "path": "/eyJqdW5rIjoicE96d1ZIOVZscTUwM2giLCJwcm90b2NvbCI6InZsIiwibW9kZSI6InByb3h5aXAiLCJwYW5lbElQcyI6W119?ed=2560"
        }
      }
    },
    {
      "tag": "node_1589",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "188.114.97.3",
          "port": 2052,
          "users": [
            {
              "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1590",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1591",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari2008.workers.dev",
          "path": "/eyJqdW5rIjoiOGVyWTVNRUFxIiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_1592",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "188.114.96.3",
          "port": 2052,
          "users": [
            {
              "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1593",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1594",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari2008.workers.dev",
          "path": "/eyJqdW5rIjoiWFhzTllRVnUiLCJwcm90b2NvbCI6InZsIiwibW9kZSI6InByb3h5aXAiLCJwYW5lbElQcyI6W119?ed=2560"
        }
      }
    },
    {
      "tag": "node_1595",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "mohammadamin.mohammadaminasgari2008.workers.dev",
          "port": 2082,
          "users": [
            {
              "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1596",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1597",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari2008.workers.dev",
          "path": "/eyJqdW5rIjoiaXBzTXhMd0lrdUwiLCJwcm90b2NvbCI6InZsIiwibW9kZSI6InByb3h5aXAiLCJwYW5lbElQcyI6W119?ed=2560"
        }
      }
    },
    {
      "tag": "node_1598",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "www.speedtest.net",
          "port": 2082,
          "users": [
            {
              "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1599",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1600",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari2008.workers.dev",
          "path": "/eyJqdW5rIjoiOTZJejllVkdDNkZpME5pRCIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_1601",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "188.114.97.3",
          "port": 2082,
          "users": [
            {
              "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1602",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1603",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari2008.workers.dev",
          "path": "/eyJqdW5rIjoiUlI2OU1ndnJVZEsiLCJwcm90b2NvbCI6InZsIiwibW9kZSI6InByb3h5aXAiLCJwYW5lbElQcyI6W119?ed=2560"
        }
      }
    },
    {
      "tag": "node_1604",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "188.114.96.3",
          "port": 2082,
          "users": [
            {
              "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1605",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1606",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari2008.workers.dev",
          "path": "/eyJqdW5rIjoiMGxMYkJDcW5tR1laIiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_1607",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "mohammadamin.mohammadaminasgari2008.workers.dev",
          "port": 443,
          "users": [
            {
              "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1608",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1609",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari2008.workers.dev",
          "path": "/eyJqdW5rIjoiUGZPc1JwcTBOZ2xlZU00NiIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_1610",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "www.speedtest.net",
          "port": 443,
          "users": [
            {
              "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1611",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1612",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari2008.workers.dev",
          "path": "/eyJqdW5rIjoiNEV2MEJCOHNXQTAiLCJwcm90b2NvbCI6InZsIiwibW9kZSI6InByb3h5aXAiLCJwYW5lbElQcyI6W119?ed=2560"
        }
      }
    },
    {
      "tag": "node_1613",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "188.114.97.3",
          "port": 443,
          "users": [
            {
              "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1614",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1615",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari2008.workers.dev",
          "path": "/eyJqdW5rIjoic1JFTnNaU01xdUdFTHA4diIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_1616",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "188.114.96.3",
          "port": 443,
          "users": [
            {
              "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1617",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1618",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari2008.workers.dev",
          "path": "/eyJqdW5rIjoidUJPRXV5YWRkSHNvYmhSViIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_1619",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "mohammadamin.mohammadaminasgari2008.workers.dev",
          "port": 8443,
          "users": [
            {
              "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1620",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1621",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari2008.workers.dev",
          "path": "/eyJqdW5rIjoiY0R3bk9uMXJjT21LSmpKUyIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_1622",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "www.speedtest.net",
          "port": 8443,
          "users": [
            {
              "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1623",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1624",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari2008.workers.dev",
          "path": "/eyJqdW5rIjoic1plSWxVSDc0bE83IiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_1625",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "188.114.97.3",
          "port": 8443,
          "users": [
            {
              "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1626",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1627",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari2008.workers.dev",
          "path": "/eyJqdW5rIjoiQWRwQ3Q1SjZmRkJ3IiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_1628",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "188.114.96.3",
          "port": 8443,
          "users": [
            {
              "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1629",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1630",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari2008.workers.dev",
          "path": "/eyJqdW5rIjoid1A1UHNPWHdoVUJnNXdjeiIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_1631",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "mohammadamin.mohammadaminasgari2008.workers.dev",
          "port": 2096,
          "users": [
            {
              "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1632",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1633",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari2008.workers.dev",
          "path": "/eyJqdW5rIjoic1NuRjhPUjU5IiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_1634",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "www.speedtest.net",
          "port": 2096,
          "users": [
            {
              "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1635",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1636",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari2008.workers.dev",
          "path": "/eyJqdW5rIjoiZkxFdFpuSEk3IiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_1637",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "188.114.97.3",
          "port": 2096,
          "users": [
            {
              "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1638",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1639",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari2008.workers.dev",
          "path": "/eyJqdW5rIjoiSDlHVTFkM1o4ZlBZRSIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_1640",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "188.114.96.3",
          "port": 2096,
          "users": [
            {
              "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1641",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "6e967c5e-0eab-4784-ad82-aed5c2bef493",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1642",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadamin.mohammadaminasgari2008.workers.dev",
          "path": "/eyJqdW5rIjoiR1BsRFo5MHliciIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_1643",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_1644",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "full:mohammadaminasgari.mohammadamin1387.workers.dev"
          ]
        }
      }
    },
    {
      "tag": "node_1645",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://dns.adguard-dns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_1646",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "94.140.14.14",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1647",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1648",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "94.140.14.14",
          "domains": [
            "full:mohammadaminasgari.mohammadamin1387.workers.dev"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1649",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_1650",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_1651",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_1652",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "port": 80,
          "users": [
            {
              "id": "106e36a6-b3cb-4672-9261-b033854a8072",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1653",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "106e36a6-b3cb-4672-9261-b033854a8072",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1654",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "path": "/eyJqdW5rIjoiR3hWMHVVNFozU0xsUUciLCJwcm90b2NvbCI6InZsIiwibW9kZSI6InByb3h5aXAiLCJwYW5lbElQcyI6W119?ed=2560"
        }
      }
    },
    {
      "tag": "node_1655",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_1656",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "full:www.speedtest.net"
          ]
        }
      }
    },
    {
      "tag": "node_1657",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://dns.adguard-dns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_1658",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "94.140.14.14",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1659",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1660",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "94.140.14.14",
          "domains": [
            "full:www.speedtest.net"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1661",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_1662",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_1663",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_1664",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "www.speedtest.net",
          "port": 80,
          "users": [
            {
              "id": "106e36a6-b3cb-4672-9261-b033854a8072",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1665",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "106e36a6-b3cb-4672-9261-b033854a8072",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1666",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "path": "/eyJqdW5rIjoiRmdublNsRXZtczhWUSIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_1667",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_1668",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ]
        }
      }
    },
    {
      "tag": "node_1669",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://dns.adguard-dns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_1670",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "94.140.14.14",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1671",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1672",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_1673",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_1674",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_1675",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "104.21.2.69",
          "port": 80,
          "users": [
            {
              "id": "106e36a6-b3cb-4672-9261-b033854a8072",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1676",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "106e36a6-b3cb-4672-9261-b033854a8072",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1677",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "path": "/eyJqdW5rIjoiMWRsTkpTUkRsQSIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_1678",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_1679",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ]
        }
      }
    },
    {
      "tag": "node_1680",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://dns.adguard-dns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_1681",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "94.140.14.14",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1682",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1683",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_1684",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_1685",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_1686",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "172.67.128.220",
          "port": 80,
          "users": [
            {
              "id": "106e36a6-b3cb-4672-9261-b033854a8072",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1687",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "106e36a6-b3cb-4672-9261-b033854a8072",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1688",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "path": "/eyJqdW5rIjoiSW1CY0tTaTNaN25XSyIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_1689",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_1690",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ]
        }
      }
    },
    {
      "tag": "node_1691",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://dns.adguard-dns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_1692",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "94.140.14.14",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1693",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1694",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_1695",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_1696",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_1697",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "[2606:4700:3037::ac43:80dc]",
          "port": 80,
          "users": [
            {
              "id": "106e36a6-b3cb-4672-9261-b033854a8072",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1698",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "106e36a6-b3cb-4672-9261-b033854a8072",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1699",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "path": "/eyJqdW5rIjoiU1ZiR3N4U1UiLCJwcm90b2NvbCI6InZsIiwibW9kZSI6InByb3h5aXAiLCJwYW5lbElQcyI6W119?ed=2560"
        }
      }
    },
    {
      "tag": "node_1700",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_1701",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ]
        }
      }
    },
    {
      "tag": "node_1702",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://dns.adguard-dns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_1703",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "94.140.14.14",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1704",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1705",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_1706",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_1707",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_1708",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "[2606:4700:3034::6815:245]",
          "port": 80,
          "users": [
            {
              "id": "106e36a6-b3cb-4672-9261-b033854a8072",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1709",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "106e36a6-b3cb-4672-9261-b033854a8072",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1710",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "path": "/eyJqdW5rIjoiQkZQYkxkOXZycVNHWSIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_1711",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_1712",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "full:mohammadaminasgari.mohammadamin1387.workers.dev"
          ]
        }
      }
    },
    {
      "tag": "node_1713",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://dns.adguard-dns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_1714",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "94.140.14.14",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1715",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1716",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "94.140.14.14",
          "domains": [
            "full:mohammadaminasgari.mohammadamin1387.workers.dev"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1717",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_1718",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_1719",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_1720",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "port": 8080,
          "users": [
            {
              "id": "106e36a6-b3cb-4672-9261-b033854a8072",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1721",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "106e36a6-b3cb-4672-9261-b033854a8072",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1722",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "path": "/eyJqdW5rIjoicW11eFE2VEMiLCJwcm90b2NvbCI6InZsIiwibW9kZSI6InByb3h5aXAiLCJwYW5lbElQcyI6W119?ed=2560"
        }
      }
    },
    {
      "tag": "node_1723",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_1724",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "full:www.speedtest.net"
          ]
        }
      }
    },
    {
      "tag": "node_1725",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://dns.adguard-dns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_1726",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "94.140.14.14",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1727",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1728",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "94.140.14.14",
          "domains": [
            "full:www.speedtest.net"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1729",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_1730",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_1731",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_1732",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "www.speedtest.net",
          "port": 8080,
          "users": [
            {
              "id": "106e36a6-b3cb-4672-9261-b033854a8072",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1733",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "106e36a6-b3cb-4672-9261-b033854a8072",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1734",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "path": "/eyJqdW5rIjoiRkZpekxTVXJ0V0U1NCIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_1735",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_1736",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ]
        }
      }
    },
    {
      "tag": "node_1737",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://dns.adguard-dns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_1738",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "94.140.14.14",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1739",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1740",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_1741",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_1742",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_1743",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "104.21.2.69",
          "port": 8080,
          "users": [
            {
              "id": "106e36a6-b3cb-4672-9261-b033854a8072",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1744",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "106e36a6-b3cb-4672-9261-b033854a8072",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1745",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "path": "/eyJqdW5rIjoiQWd6cXc1Sllqd2pQU3dqIiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_1746",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_1747",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ]
        }
      }
    },
    {
      "tag": "node_1748",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://dns.adguard-dns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_1749",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "94.140.14.14",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1750",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1751",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_1752",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_1753",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_1754",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "172.67.128.220",
          "port": 8080,
          "users": [
            {
              "id": "106e36a6-b3cb-4672-9261-b033854a8072",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1755",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "106e36a6-b3cb-4672-9261-b033854a8072",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1756",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "path": "/eyJqdW5rIjoidlBxQzh6akMiLCJwcm90b2NvbCI6InZsIiwibW9kZSI6InByb3h5aXAiLCJwYW5lbElQcyI6W119?ed=2560"
        }
      }
    },
    {
      "tag": "node_1757",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_1758",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ]
        }
      }
    },
    {
      "tag": "node_1759",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://dns.adguard-dns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_1760",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "94.140.14.14",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1761",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1762",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_1763",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_1764",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_1765",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "[2606:4700:3037::ac43:80dc]",
          "port": 8080,
          "users": [
            {
              "id": "106e36a6-b3cb-4672-9261-b033854a8072",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1766",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "106e36a6-b3cb-4672-9261-b033854a8072",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1767",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "path": "/eyJqdW5rIjoiQnB5RUxHTXo0NSIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_1768",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_1769",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ]
        }
      }
    },
    {
      "tag": "node_1770",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://dns.adguard-dns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_1771",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "94.140.14.14",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1772",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1773",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_1774",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_1775",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_1776",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "[2606:4700:3034::6815:245]",
          "port": 8080,
          "users": [
            {
              "id": "106e36a6-b3cb-4672-9261-b033854a8072",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1777",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "106e36a6-b3cb-4672-9261-b033854a8072",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1778",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "path": "/eyJqdW5rIjoib3Z4WlhNNDBFbSIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_1779",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_1780",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "full:mohammadaminasgari.mohammadamin1387.workers.dev"
          ]
        }
      }
    },
    {
      "tag": "node_1781",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://dns.adguard-dns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_1782",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "94.140.14.14",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1783",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1784",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "94.140.14.14",
          "domains": [
            "full:mohammadaminasgari.mohammadamin1387.workers.dev"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1785",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_1786",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_1787",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_1788",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "port": 8880,
          "users": [
            {
              "id": "106e36a6-b3cb-4672-9261-b033854a8072",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1789",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "106e36a6-b3cb-4672-9261-b033854a8072",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1790",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "path": "/eyJqdW5rIjoidlJYRE9FRG4zRTRlZkkiLCJwcm90b2NvbCI6InZsIiwibW9kZSI6InByb3h5aXAiLCJwYW5lbElQcyI6W119?ed=2560"
        }
      }
    },
    {
      "tag": "node_1791",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_1792",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "full:www.speedtest.net"
          ]
        }
      }
    },
    {
      "tag": "node_1793",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://dns.adguard-dns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_1794",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "94.140.14.14",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1795",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1796",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "94.140.14.14",
          "domains": [
            "full:www.speedtest.net"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1797",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_1798",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_1799",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_1800",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "www.speedtest.net",
          "port": 8880,
          "users": [
            {
              "id": "106e36a6-b3cb-4672-9261-b033854a8072",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1801",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "106e36a6-b3cb-4672-9261-b033854a8072",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1802",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "path": "/eyJqdW5rIjoidFcyZmJRMkRTZVREcyIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_1803",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_1804",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ]
        }
      }
    },
    {
      "tag": "node_1805",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://dns.adguard-dns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_1806",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "94.140.14.14",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1807",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1808",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_1809",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_1810",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_1811",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "104.21.2.69",
          "port": 8880,
          "users": [
            {
              "id": "106e36a6-b3cb-4672-9261-b033854a8072",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1812",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "106e36a6-b3cb-4672-9261-b033854a8072",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1813",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "path": "/eyJqdW5rIjoibXV6cUNXZ3FmIiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_1814",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_1815",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ]
        }
      }
    },
    {
      "tag": "node_1816",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://dns.adguard-dns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_1817",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "94.140.14.14",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1818",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1819",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_1820",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_1821",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_1822",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "172.67.128.220",
          "port": 8880,
          "users": [
            {
              "id": "106e36a6-b3cb-4672-9261-b033854a8072",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1823",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "106e36a6-b3cb-4672-9261-b033854a8072",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1824",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "path": "/eyJqdW5rIjoiNXhXRnF0YWtjU3dNMkRxZSIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_1825",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_1826",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ]
        }
      }
    },
    {
      "tag": "node_1827",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://dns.adguard-dns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_1828",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "94.140.14.14",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1829",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1830",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_1831",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_1832",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_1833",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "[2606:4700:3037::ac43:80dc]",
          "port": 8880,
          "users": [
            {
              "id": "106e36a6-b3cb-4672-9261-b033854a8072",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1834",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "106e36a6-b3cb-4672-9261-b033854a8072",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1835",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "path": "/eyJqdW5rIjoiaGJoWDVHbDEiLCJwcm90b2NvbCI6InZsIiwibW9kZSI6InByb3h5aXAiLCJwYW5lbElQcyI6W119?ed=2560"
        }
      }
    },
    {
      "tag": "node_1836",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_1837",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ]
        }
      }
    },
    {
      "tag": "node_1838",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://dns.adguard-dns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_1839",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "94.140.14.14",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1840",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1841",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_1842",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_1843",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_1844",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "[2606:4700:3034::6815:245]",
          "port": 8880,
          "users": [
            {
              "id": "106e36a6-b3cb-4672-9261-b033854a8072",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1845",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "106e36a6-b3cb-4672-9261-b033854a8072",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1846",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "path": "/eyJqdW5rIjoiQlZ2VUFRdlIiLCJwcm90b2NvbCI6InZsIiwibW9kZSI6InByb3h5aXAiLCJwYW5lbElQcyI6W119?ed=2560"
        }
      }
    },
    {
      "tag": "node_1847",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_1848",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "full:mohammadaminasgari.mohammadamin1387.workers.dev"
          ]
        }
      }
    },
    {
      "tag": "node_1849",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://dns.adguard-dns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_1850",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "94.140.14.14",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1851",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1852",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "94.140.14.14",
          "domains": [
            "full:mohammadaminasgari.mohammadamin1387.workers.dev"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1853",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_1854",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_1855",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_1856",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "port": 2052,
          "users": [
            {
              "id": "106e36a6-b3cb-4672-9261-b033854a8072",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1857",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "106e36a6-b3cb-4672-9261-b033854a8072",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1858",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "path": "/eyJqdW5rIjoic2VCZmp5c05lbSIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_1859",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_1860",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "full:www.speedtest.net"
          ]
        }
      }
    },
    {
      "tag": "node_1861",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://dns.adguard-dns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_1862",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "94.140.14.14",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1863",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1864",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "94.140.14.14",
          "domains": [
            "full:www.speedtest.net"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1865",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_1866",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_1867",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_1868",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "www.speedtest.net",
          "port": 2052,
          "users": [
            {
              "id": "106e36a6-b3cb-4672-9261-b033854a8072",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1869",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "106e36a6-b3cb-4672-9261-b033854a8072",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1870",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "path": "/eyJqdW5rIjoiRTVTajh4a1Y2V1hvIiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_1871",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_1872",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ]
        }
      }
    },
    {
      "tag": "node_1873",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://dns.adguard-dns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_1874",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "94.140.14.14",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1875",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1876",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_1877",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_1878",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_1879",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "104.21.2.69",
          "port": 2052,
          "users": [
            {
              "id": "106e36a6-b3cb-4672-9261-b033854a8072",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1880",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "106e36a6-b3cb-4672-9261-b033854a8072",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1881",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "path": "/eyJqdW5rIjoibzhBSHZBam1xYyIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_1882",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_1883",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ]
        }
      }
    },
    {
      "tag": "node_1884",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://dns.adguard-dns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_1885",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "94.140.14.14",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1886",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1887",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_1888",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_1889",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_1890",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "172.67.128.220",
          "port": 2052,
          "users": [
            {
              "id": "106e36a6-b3cb-4672-9261-b033854a8072",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1891",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "106e36a6-b3cb-4672-9261-b033854a8072",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1892",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "path": "/eyJqdW5rIjoic3lhVXR6Wks1WVZCamRoIiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_1893",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_1894",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ]
        }
      }
    },
    {
      "tag": "node_1895",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://dns.adguard-dns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_1896",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "94.140.14.14",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1897",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1898",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_1899",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_1900",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_1901",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "[2606:4700:3037::ac43:80dc]",
          "port": 2052,
          "users": [
            {
              "id": "106e36a6-b3cb-4672-9261-b033854a8072",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1902",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "106e36a6-b3cb-4672-9261-b033854a8072",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1903",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "path": "/eyJqdW5rIjoiTXd6Q0t3SDk2bXoiLCJwcm90b2NvbCI6InZsIiwibW9kZSI6InByb3h5aXAiLCJwYW5lbElQcyI6W119?ed=2560"
        }
      }
    },
    {
      "tag": "node_1904",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_1905",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ]
        }
      }
    },
    {
      "tag": "node_1906",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://dns.adguard-dns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_1907",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "94.140.14.14",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1908",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1909",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_1910",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_1911",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_1912",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "[2606:4700:3034::6815:245]",
          "port": 2052,
          "users": [
            {
              "id": "106e36a6-b3cb-4672-9261-b033854a8072",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1913",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "106e36a6-b3cb-4672-9261-b033854a8072",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1914",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "path": "/eyJqdW5rIjoiOEFpSmVQTUEzMiIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_1915",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_1916",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "full:mohammadaminasgari.mohammadamin1387.workers.dev"
          ]
        }
      }
    },
    {
      "tag": "node_1917",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://dns.adguard-dns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_1918",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "94.140.14.14",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1919",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1920",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "94.140.14.14",
          "domains": [
            "full:mohammadaminasgari.mohammadamin1387.workers.dev"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1921",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_1922",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_1923",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_1924",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "port": 2082,
          "users": [
            {
              "id": "106e36a6-b3cb-4672-9261-b033854a8072",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1925",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "106e36a6-b3cb-4672-9261-b033854a8072",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1926",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "path": "/eyJqdW5rIjoianJoYzU5RTZRIiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_1927",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_1928",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "full:www.speedtest.net"
          ]
        }
      }
    },
    {
      "tag": "node_1929",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://dns.adguard-dns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_1930",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "94.140.14.14",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1931",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1932",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "94.140.14.14",
          "domains": [
            "full:www.speedtest.net"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1933",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_1934",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_1935",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_1936",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "www.speedtest.net",
          "port": 2082,
          "users": [
            {
              "id": "106e36a6-b3cb-4672-9261-b033854a8072",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1937",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "106e36a6-b3cb-4672-9261-b033854a8072",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1938",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "path": "/eyJqdW5rIjoicGdUWWsxNjRhUWNQMVpRIiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_1939",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_1940",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ]
        }
      }
    },
    {
      "tag": "node_1941",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://dns.adguard-dns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_1942",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "94.140.14.14",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1943",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1944",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_1945",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_1946",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_1947",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "104.21.2.69",
          "port": 2082,
          "users": [
            {
              "id": "106e36a6-b3cb-4672-9261-b033854a8072",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1948",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "106e36a6-b3cb-4672-9261-b033854a8072",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1949",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "path": "/eyJqdW5rIjoiQTJES0pNeUExdVBZIiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_1950",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_1951",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ]
        }
      }
    },
    {
      "tag": "node_1952",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://dns.adguard-dns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_1953",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "94.140.14.14",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1954",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1955",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_1956",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_1957",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_1958",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "172.67.128.220",
          "port": 2082,
          "users": [
            {
              "id": "106e36a6-b3cb-4672-9261-b033854a8072",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1959",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "106e36a6-b3cb-4672-9261-b033854a8072",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1960",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "path": "/eyJqdW5rIjoiRkVJUVVQOUdTMXkiLCJwcm90b2NvbCI6InZsIiwibW9kZSI6InByb3h5aXAiLCJwYW5lbElQcyI6W119?ed=2560"
        }
      }
    },
    {
      "tag": "node_1961",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_1962",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ]
        }
      }
    },
    {
      "tag": "node_1963",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://dns.adguard-dns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_1964",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "94.140.14.14",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1965",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1966",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_1967",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_1968",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_1969",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "[2606:4700:3037::ac43:80dc]",
          "port": 2082,
          "users": [
            {
              "id": "106e36a6-b3cb-4672-9261-b033854a8072",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1970",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "106e36a6-b3cb-4672-9261-b033854a8072",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1971",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "path": "/eyJqdW5rIjoiQmkwMVJEc3VyNE0iLCJwcm90b2NvbCI6InZsIiwibW9kZSI6InByb3h5aXAiLCJwYW5lbElQcyI6W119?ed=2560"
        }
      }
    },
    {
      "tag": "node_1972",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_1973",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ]
        }
      }
    },
    {
      "tag": "node_1974",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://dns.adguard-dns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_1975",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "94.140.14.14",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1976",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1977",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_1978",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_1979",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_1980",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "[2606:4700:3034::6815:245]",
          "port": 2082,
          "users": [
            {
              "id": "106e36a6-b3cb-4672-9261-b033854a8072",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1981",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "106e36a6-b3cb-4672-9261-b033854a8072",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1982",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "path": "/eyJqdW5rIjoiOTZMeloxU0RqMlAiLCJwcm90b2NvbCI6InZsIiwibW9kZSI6InByb3h5aXAiLCJwYW5lbElQcyI6W119?ed=2560"
        }
      }
    },
    {
      "tag": "node_1983",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_1984",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "full:mohammadaminasgari.mohammadamin1387.workers.dev"
          ]
        }
      }
    },
    {
      "tag": "node_1985",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://dns.adguard-dns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_1986",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "94.140.14.14",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1987",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1988",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "94.140.14.14",
          "domains": [
            "full:mohammadaminasgari.mohammadamin1387.workers.dev"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1989",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_1990",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_1991",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_1992",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "port": 443,
          "users": [
            {
              "id": "106e36a6-b3cb-4672-9261-b033854a8072",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_1993",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "106e36a6-b3cb-4672-9261-b033854a8072",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_1994",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "path": "/eyJqdW5rIjoiQ0tITTVQUmR5emg0VkhVRiIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_1995",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_1996",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "full:www.speedtest.net"
          ]
        }
      }
    },
    {
      "tag": "node_1997",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://dns.adguard-dns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_1998",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "94.140.14.14",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_1999",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_2000",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "94.140.14.14",
          "domains": [
            "full:www.speedtest.net"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_2001",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_2002",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_2003",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_2004",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "www.speedtest.net",
          "port": 443,
          "users": [
            {
              "id": "106e36a6-b3cb-4672-9261-b033854a8072",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_2005",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "106e36a6-b3cb-4672-9261-b033854a8072",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_2006",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "path": "/eyJqdW5rIjoiNVN2Tk41T21GaCIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_2007",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_2008",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ]
        }
      }
    },
    {
      "tag": "node_2009",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://dns.adguard-dns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_2010",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "94.140.14.14",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_2011",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_2012",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_2013",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_2014",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_2015",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "104.21.2.69",
          "port": 443,
          "users": [
            {
              "id": "106e36a6-b3cb-4672-9261-b033854a8072",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_2016",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "106e36a6-b3cb-4672-9261-b033854a8072",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_2017",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "path": "/eyJqdW5rIjoicDFSSmR5TGZld3gxbXFsIiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_2018",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_2019",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ]
        }
      }
    },
    {
      "tag": "node_2020",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://dns.adguard-dns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_2021",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "94.140.14.14",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_2022",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_2023",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_2024",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_2025",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_2026",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "172.67.128.220",
          "port": 443,
          "users": [
            {
              "id": "106e36a6-b3cb-4672-9261-b033854a8072",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_2027",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "106e36a6-b3cb-4672-9261-b033854a8072",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_2028",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "path": "/eyJqdW5rIjoiT0loaGNEc3Q2OFMiLCJwcm90b2NvbCI6InZsIiwibW9kZSI6InByb3h5aXAiLCJwYW5lbElQcyI6W119?ed=2560"
        }
      }
    },
    {
      "tag": "node_2029",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_2030",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ]
        }
      }
    },
    {
      "tag": "node_2031",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://dns.adguard-dns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_2032",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "94.140.14.14",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_2033",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_2034",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_2035",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_2036",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_2037",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "[2606:4700:3037::ac43:80dc]",
          "port": 443,
          "users": [
            {
              "id": "106e36a6-b3cb-4672-9261-b033854a8072",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_2038",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "106e36a6-b3cb-4672-9261-b033854a8072",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_2039",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "path": "/eyJqdW5rIjoiOVdWUFZ4TzlDYXBMZEsiLCJwcm90b2NvbCI6InZsIiwibW9kZSI6InByb3h5aXAiLCJwYW5lbElQcyI6W119?ed=2560"
        }
      }
    },
    {
      "tag": "node_2040",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_2041",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ]
        }
      }
    },
    {
      "tag": "node_2042",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://dns.adguard-dns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_2043",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "94.140.14.14",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_2044",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_2045",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_2046",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_2047",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_2048",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "[2606:4700:3034::6815:245]",
          "port": 443,
          "users": [
            {
              "id": "106e36a6-b3cb-4672-9261-b033854a8072",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_2049",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "106e36a6-b3cb-4672-9261-b033854a8072",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_2050",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "path": "/eyJqdW5rIjoibEdqZW14WEVsIiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_2051",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_2052",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "full:mohammadaminasgari.mohammadamin1387.workers.dev"
          ]
        }
      }
    },
    {
      "tag": "node_2053",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://dns.adguard-dns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_2054",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "94.140.14.14",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_2055",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_2056",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "94.140.14.14",
          "domains": [
            "full:mohammadaminasgari.mohammadamin1387.workers.dev"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_2057",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_2058",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_2059",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_2060",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "port": 8443,
          "users": [
            {
              "id": "106e36a6-b3cb-4672-9261-b033854a8072",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_2061",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "106e36a6-b3cb-4672-9261-b033854a8072",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_2062",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "path": "/eyJqdW5rIjoiNnM1ZkJacjEzOSIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_2063",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_2064",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "full:www.speedtest.net"
          ]
        }
      }
    },
    {
      "tag": "node_2065",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://dns.adguard-dns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_2066",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "94.140.14.14",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_2067",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_2068",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "94.140.14.14",
          "domains": [
            "full:www.speedtest.net"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_2069",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_2070",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_2071",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_2072",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "www.speedtest.net",
          "port": 8443,
          "users": [
            {
              "id": "106e36a6-b3cb-4672-9261-b033854a8072",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_2073",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "106e36a6-b3cb-4672-9261-b033854a8072",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_2074",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "path": "/eyJqdW5rIjoiRG5oMlBqWHVqNUdlM1U3TCIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_2075",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_2076",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ]
        }
      }
    },
    {
      "tag": "node_2077",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://dns.adguard-dns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_2078",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "94.140.14.14",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_2079",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_2080",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_2081",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_2082",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_2083",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "104.21.2.69",
          "port": 8443,
          "users": [
            {
              "id": "106e36a6-b3cb-4672-9261-b033854a8072",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_2084",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "106e36a6-b3cb-4672-9261-b033854a8072",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_2085",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "path": "/eyJqdW5rIjoib0J6ZWoxNG5uTXciLCJwcm90b2NvbCI6InZsIiwibW9kZSI6InByb3h5aXAiLCJwYW5lbElQcyI6W119?ed=2560"
        }
      }
    },
    {
      "tag": "node_2086",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_2087",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ]
        }
      }
    },
    {
      "tag": "node_2088",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://dns.adguard-dns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_2089",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "94.140.14.14",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_2090",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_2091",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_2092",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_2093",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_2094",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "172.67.128.220",
          "port": 8443,
          "users": [
            {
              "id": "106e36a6-b3cb-4672-9261-b033854a8072",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_2095",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "106e36a6-b3cb-4672-9261-b033854a8072",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_2096",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "path": "/eyJqdW5rIjoiMUtaODJtNGt3aCIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_2097",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_2098",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ]
        }
      }
    },
    {
      "tag": "node_2099",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://dns.adguard-dns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_2100",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "94.140.14.14",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_2101",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_2102",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_2103",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_2104",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_2105",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "[2606:4700:3037::ac43:80dc]",
          "port": 8443,
          "users": [
            {
              "id": "106e36a6-b3cb-4672-9261-b033854a8072",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_2106",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "106e36a6-b3cb-4672-9261-b033854a8072",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_2107",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "path": "/eyJqdW5rIjoiZllGNmY4V2JVM29TQXdPIiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_2108",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_2109",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ]
        }
      }
    },
    {
      "tag": "node_2110",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://dns.adguard-dns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_2111",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "94.140.14.14",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_2112",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_2113",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_2114",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_2115",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_2116",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "[2606:4700:3034::6815:245]",
          "port": 8443,
          "users": [
            {
              "id": "106e36a6-b3cb-4672-9261-b033854a8072",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_2117",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "106e36a6-b3cb-4672-9261-b033854a8072",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_2118",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "path": "/eyJqdW5rIjoicUdTYnJtT1BsMSIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_2119",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_2120",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "full:mohammadaminasgari.mohammadamin1387.workers.dev"
          ]
        }
      }
    },
    {
      "tag": "node_2121",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://dns.adguard-dns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_2122",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "94.140.14.14",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_2123",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_2124",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "94.140.14.14",
          "domains": [
            "full:mohammadaminasgari.mohammadamin1387.workers.dev"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_2125",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_2126",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_2127",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_2128",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "port": 2096,
          "users": [
            {
              "id": "106e36a6-b3cb-4672-9261-b033854a8072",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_2129",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "106e36a6-b3cb-4672-9261-b033854a8072",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_2130",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "path": "/eyJqdW5rIjoidHRWRjlaMDFzVyIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_2131",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_2132",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "full:www.speedtest.net"
          ]
        }
      }
    },
    {
      "tag": "node_2133",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://dns.adguard-dns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_2134",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "94.140.14.14",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_2135",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_2136",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "94.140.14.14",
          "domains": [
            "full:www.speedtest.net"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_2137",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_2138",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_2139",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_2140",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "www.speedtest.net",
          "port": 2096,
          "users": [
            {
              "id": "106e36a6-b3cb-4672-9261-b033854a8072",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_2141",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "106e36a6-b3cb-4672-9261-b033854a8072",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_2142",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "path": "/eyJqdW5rIjoiVUZWVm5UOXYwRGI0IiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_2143",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_2144",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ]
        }
      }
    },
    {
      "tag": "node_2145",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://dns.adguard-dns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_2146",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "94.140.14.14",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_2147",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_2148",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_2149",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_2150",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_2151",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "104.21.2.69",
          "port": 2096,
          "users": [
            {
              "id": "106e36a6-b3cb-4672-9261-b033854a8072",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_2152",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "106e36a6-b3cb-4672-9261-b033854a8072",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_2153",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "path": "/eyJqdW5rIjoidm1kMTJBY0hRUE1QTyIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_2154",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_2155",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ]
        }
      }
    },
    {
      "tag": "node_2156",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://dns.adguard-dns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_2157",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "94.140.14.14",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_2158",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_2159",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_2160",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_2161",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_2162",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "172.67.128.220",
          "port": 2096,
          "users": [
            {
              "id": "106e36a6-b3cb-4672-9261-b033854a8072",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_2163",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "106e36a6-b3cb-4672-9261-b033854a8072",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_2164",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "path": "/eyJqdW5rIjoiajJydWszZllack9JIiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_2165",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_2166",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ]
        }
      }
    },
    {
      "tag": "node_2167",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://dns.adguard-dns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_2168",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "94.140.14.14",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_2169",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_2170",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_2171",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_2172",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_2173",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "[2606:4700:3037::ac43:80dc]",
          "port": 2096,
          "users": [
            {
              "id": "106e36a6-b3cb-4672-9261-b033854a8072",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_2174",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "106e36a6-b3cb-4672-9261-b033854a8072",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_2175",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "path": "/eyJqdW5rIjoiMW5maHFtUFkiLCJwcm90b2NvbCI6InZsIiwibW9kZSI6InByb3h5aXAiLCJwYW5lbElQcyI6W119?ed=2560"
        }
      }
    },
    {
      "tag": "node_2176",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_2177",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ]
        }
      }
    },
    {
      "tag": "node_2178",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://dns.adguard-dns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_2179",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "94.140.14.14",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_2180",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_2181",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_2182",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_2183",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_2184",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "[2606:4700:3034::6815:245]",
          "port": 2096,
          "users": [
            {
              "id": "106e36a6-b3cb-4672-9261-b033854a8072",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_2185",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "106e36a6-b3cb-4672-9261-b033854a8072",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_2186",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "path": "/eyJqdW5rIjoiWU5SZkNnZHhaIiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_2187",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "tag": "node_2188",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "fakedns",
          "domains": [
            "geosite:category-ir",
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe",
            "full:mohammadaminasgari.mohammadamin1387.workers.dev",
            "full:www.speedtest.net"
          ]
        }
      }
    },
    {
      "tag": "node_2189",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "https://dns.adguard-dns.com/dns-query",
          "tag": "remote-dns"
        }
      }
    },
    {
      "tag": "node_2190",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "94.140.14.14",
          "domains": [
            "geosite:category-ir"
          ],
          "expectIPs": [
            "geoip:ir"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_2191",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "178.22.122.100",
          "domains": [
            "geosite:openai",
            "geosite:microsoft",
            "geosite:oracle",
            "geosite:docker",
            "geosite:adobe"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_2192",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "94.140.14.14",
          "domains": [
            "full:mohammadaminasgari.mohammadamin1387.workers.dev",
            "full:www.speedtest.net"
          ],
          "skipFallback": true
        }
      }
    },
    {
      "tag": "node_2193",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10808,
          "protocol": "socks",
          "settings": {
            "auth": "noauth",
            "udp": true,
            "userLevel": 8
          },
          "sniffing": {
            "destOverride": [
              "http",
              "tls",
              "fakedns"
            ],
            "enabled": true,
            "routeOnly": true
          },
          "tag": "socks-in"
        }
      }
    },
    {
      "tag": "node_2194",
      "protocol": "custom",
      "settings": {
        "raw": {
          "port": 10853,
          "protocol": "dokodemo-door",
          "settings": {
            "address": "1.1.1.1",
            "network": "tcp,udp",
            "port": 53
          },
          "tag": "dns-in"
        }
      }
    },
    {
      "tag": "node_2195",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "1.1.1.1",
          "network": "tcp,udp",
          "port": 53
        }
      }
    },
    {
      "tag": "node_2196",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "port": 80,
          "users": [
            {
              "id": "106e36a6-b3cb-4672-9261-b033854a8072",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_2197",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "106e36a6-b3cb-4672-9261-b033854a8072",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_2198",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "path": "/eyJqdW5rIjoiR3hWMHVVNFozU0xsUUciLCJwcm90b2NvbCI6InZsIiwibW9kZSI6InByb3h5aXAiLCJwYW5lbElQcyI6W119?ed=2560"
        }
      }
    },
    {
      "tag": "node_2199",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "www.speedtest.net",
          "port": 80,
          "users": [
            {
              "id": "106e36a6-b3cb-4672-9261-b033854a8072",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_2200",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "106e36a6-b3cb-4672-9261-b033854a8072",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_2201",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "path": "/eyJqdW5rIjoiRmdublNsRXZtczhWUSIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_2202",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "104.21.2.69",
          "port": 80,
          "users": [
            {
              "id": "106e36a6-b3cb-4672-9261-b033854a8072",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_2203",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "106e36a6-b3cb-4672-9261-b033854a8072",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_2204",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "path": "/eyJqdW5rIjoiMWRsTkpTUkRsQSIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_2205",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "172.67.128.220",
          "port": 80,
          "users": [
            {
              "id": "106e36a6-b3cb-4672-9261-b033854a8072",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_2206",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "106e36a6-b3cb-4672-9261-b033854a8072",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_2207",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "path": "/eyJqdW5rIjoiSW1CY0tTaTNaN25XSyIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_2208",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "[2606:4700:3037::ac43:80dc]",
          "port": 80,
          "users": [
            {
              "id": "106e36a6-b3cb-4672-9261-b033854a8072",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_2209",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "106e36a6-b3cb-4672-9261-b033854a8072",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_2210",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "path": "/eyJqdW5rIjoiU1ZiR3N4U1UiLCJwcm90b2NvbCI6InZsIiwibW9kZSI6InByb3h5aXAiLCJwYW5lbElQcyI6W119?ed=2560"
        }
      }
    },
    {
      "tag": "node_2211",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "[2606:4700:3034::6815:245]",
          "port": 80,
          "users": [
            {
              "id": "106e36a6-b3cb-4672-9261-b033854a8072",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_2212",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "106e36a6-b3cb-4672-9261-b033854a8072",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_2213",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "path": "/eyJqdW5rIjoiQkZQYkxkOXZycVNHWSIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_2214",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "port": 8080,
          "users": [
            {
              "id": "106e36a6-b3cb-4672-9261-b033854a8072",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_2215",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "106e36a6-b3cb-4672-9261-b033854a8072",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_2216",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "path": "/eyJqdW5rIjoicW11eFE2VEMiLCJwcm90b2NvbCI6InZsIiwibW9kZSI6InByb3h5aXAiLCJwYW5lbElQcyI6W119?ed=2560"
        }
      }
    },
    {
      "tag": "node_2217",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "www.speedtest.net",
          "port": 8080,
          "users": [
            {
              "id": "106e36a6-b3cb-4672-9261-b033854a8072",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_2218",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "106e36a6-b3cb-4672-9261-b033854a8072",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_2219",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "path": "/eyJqdW5rIjoiRkZpekxTVXJ0V0U1NCIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_2220",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "104.21.2.69",
          "port": 8080,
          "users": [
            {
              "id": "106e36a6-b3cb-4672-9261-b033854a8072",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_2221",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "106e36a6-b3cb-4672-9261-b033854a8072",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_2222",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "path": "/eyJqdW5rIjoiQWd6cXc1Sllqd2pQU3dqIiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_2223",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "172.67.128.220",
          "port": 8080,
          "users": [
            {
              "id": "106e36a6-b3cb-4672-9261-b033854a8072",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_2224",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "106e36a6-b3cb-4672-9261-b033854a8072",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_2225",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "path": "/eyJqdW5rIjoidlBxQzh6akMiLCJwcm90b2NvbCI6InZsIiwibW9kZSI6InByb3h5aXAiLCJwYW5lbElQcyI6W119?ed=2560"
        }
      }
    },
    {
      "tag": "node_2226",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "[2606:4700:3037::ac43:80dc]",
          "port": 8080,
          "users": [
            {
              "id": "106e36a6-b3cb-4672-9261-b033854a8072",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_2227",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "106e36a6-b3cb-4672-9261-b033854a8072",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_2228",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "path": "/eyJqdW5rIjoiQnB5RUxHTXo0NSIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_2229",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "[2606:4700:3034::6815:245]",
          "port": 8080,
          "users": [
            {
              "id": "106e36a6-b3cb-4672-9261-b033854a8072",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_2230",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "106e36a6-b3cb-4672-9261-b033854a8072",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_2231",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "path": "/eyJqdW5rIjoib3Z4WlhNNDBFbSIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_2232",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "port": 8880,
          "users": [
            {
              "id": "106e36a6-b3cb-4672-9261-b033854a8072",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_2233",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "106e36a6-b3cb-4672-9261-b033854a8072",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_2234",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "path": "/eyJqdW5rIjoidlJYRE9FRG4zRTRlZkkiLCJwcm90b2NvbCI6InZsIiwibW9kZSI6InByb3h5aXAiLCJwYW5lbElQcyI6W119?ed=2560"
        }
      }
    },
    {
      "tag": "node_2235",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "www.speedtest.net",
          "port": 8880,
          "users": [
            {
              "id": "106e36a6-b3cb-4672-9261-b033854a8072",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_2236",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "106e36a6-b3cb-4672-9261-b033854a8072",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_2237",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "path": "/eyJqdW5rIjoidFcyZmJRMkRTZVREcyIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_2238",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "104.21.2.69",
          "port": 8880,
          "users": [
            {
              "id": "106e36a6-b3cb-4672-9261-b033854a8072",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_2239",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "106e36a6-b3cb-4672-9261-b033854a8072",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_2240",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "path": "/eyJqdW5rIjoibXV6cUNXZ3FmIiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_2241",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "172.67.128.220",
          "port": 8880,
          "users": [
            {
              "id": "106e36a6-b3cb-4672-9261-b033854a8072",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_2242",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "106e36a6-b3cb-4672-9261-b033854a8072",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_2243",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "path": "/eyJqdW5rIjoiNXhXRnF0YWtjU3dNMkRxZSIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_2244",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "[2606:4700:3037::ac43:80dc]",
          "port": 8880,
          "users": [
            {
              "id": "106e36a6-b3cb-4672-9261-b033854a8072",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_2245",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "106e36a6-b3cb-4672-9261-b033854a8072",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_2246",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "path": "/eyJqdW5rIjoiaGJoWDVHbDEiLCJwcm90b2NvbCI6InZsIiwibW9kZSI6InByb3h5aXAiLCJwYW5lbElQcyI6W119?ed=2560"
        }
      }
    },
    {
      "tag": "node_2247",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "[2606:4700:3034::6815:245]",
          "port": 8880,
          "users": [
            {
              "id": "106e36a6-b3cb-4672-9261-b033854a8072",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_2248",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "106e36a6-b3cb-4672-9261-b033854a8072",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_2249",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "path": "/eyJqdW5rIjoiQlZ2VUFRdlIiLCJwcm90b2NvbCI6InZsIiwibW9kZSI6InByb3h5aXAiLCJwYW5lbElQcyI6W119?ed=2560"
        }
      }
    },
    {
      "tag": "node_2250",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "port": 2052,
          "users": [
            {
              "id": "106e36a6-b3cb-4672-9261-b033854a8072",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_2251",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "106e36a6-b3cb-4672-9261-b033854a8072",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_2252",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "path": "/eyJqdW5rIjoic2VCZmp5c05lbSIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_2253",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "www.speedtest.net",
          "port": 2052,
          "users": [
            {
              "id": "106e36a6-b3cb-4672-9261-b033854a8072",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_2254",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "106e36a6-b3cb-4672-9261-b033854a8072",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_2255",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "path": "/eyJqdW5rIjoiRTVTajh4a1Y2V1hvIiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_2256",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "104.21.2.69",
          "port": 2052,
          "users": [
            {
              "id": "106e36a6-b3cb-4672-9261-b033854a8072",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_2257",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "106e36a6-b3cb-4672-9261-b033854a8072",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_2258",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "path": "/eyJqdW5rIjoibzhBSHZBam1xYyIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_2259",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "172.67.128.220",
          "port": 2052,
          "users": [
            {
              "id": "106e36a6-b3cb-4672-9261-b033854a8072",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_2260",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "106e36a6-b3cb-4672-9261-b033854a8072",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_2261",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "path": "/eyJqdW5rIjoic3lhVXR6Wks1WVZCamRoIiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_2262",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "[2606:4700:3037::ac43:80dc]",
          "port": 2052,
          "users": [
            {
              "id": "106e36a6-b3cb-4672-9261-b033854a8072",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_2263",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "106e36a6-b3cb-4672-9261-b033854a8072",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_2264",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "path": "/eyJqdW5rIjoiTXd6Q0t3SDk2bXoiLCJwcm90b2NvbCI6InZsIiwibW9kZSI6InByb3h5aXAiLCJwYW5lbElQcyI6W119?ed=2560"
        }
      }
    },
    {
      "tag": "node_2265",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "[2606:4700:3034::6815:245]",
          "port": 2052,
          "users": [
            {
              "id": "106e36a6-b3cb-4672-9261-b033854a8072",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_2266",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "106e36a6-b3cb-4672-9261-b033854a8072",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_2267",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "path": "/eyJqdW5rIjoiOEFpSmVQTUEzMiIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_2268",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "port": 2082,
          "users": [
            {
              "id": "106e36a6-b3cb-4672-9261-b033854a8072",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_2269",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "106e36a6-b3cb-4672-9261-b033854a8072",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_2270",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "path": "/eyJqdW5rIjoianJoYzU5RTZRIiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_2271",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "www.speedtest.net",
          "port": 2082,
          "users": [
            {
              "id": "106e36a6-b3cb-4672-9261-b033854a8072",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_2272",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "106e36a6-b3cb-4672-9261-b033854a8072",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_2273",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "path": "/eyJqdW5rIjoicGdUWWsxNjRhUWNQMVpRIiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_2274",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "104.21.2.69",
          "port": 2082,
          "users": [
            {
              "id": "106e36a6-b3cb-4672-9261-b033854a8072",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_2275",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "106e36a6-b3cb-4672-9261-b033854a8072",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_2276",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "path": "/eyJqdW5rIjoiQTJES0pNeUExdVBZIiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_2277",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "172.67.128.220",
          "port": 2082,
          "users": [
            {
              "id": "106e36a6-b3cb-4672-9261-b033854a8072",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_2278",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "106e36a6-b3cb-4672-9261-b033854a8072",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_2279",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "path": "/eyJqdW5rIjoiRkVJUVVQOUdTMXkiLCJwcm90b2NvbCI6InZsIiwibW9kZSI6InByb3h5aXAiLCJwYW5lbElQcyI6W119?ed=2560"
        }
      }
    },
    {
      "tag": "node_2280",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "[2606:4700:3037::ac43:80dc]",
          "port": 2082,
          "users": [
            {
              "id": "106e36a6-b3cb-4672-9261-b033854a8072",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_2281",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "106e36a6-b3cb-4672-9261-b033854a8072",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_2282",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "path": "/eyJqdW5rIjoiQmkwMVJEc3VyNE0iLCJwcm90b2NvbCI6InZsIiwibW9kZSI6InByb3h5aXAiLCJwYW5lbElQcyI6W119?ed=2560"
        }
      }
    },
    {
      "tag": "node_2283",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "[2606:4700:3034::6815:245]",
          "port": 2082,
          "users": [
            {
              "id": "106e36a6-b3cb-4672-9261-b033854a8072",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_2284",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "106e36a6-b3cb-4672-9261-b033854a8072",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_2285",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "path": "/eyJqdW5rIjoiOTZMeloxU0RqMlAiLCJwcm90b2NvbCI6InZsIiwibW9kZSI6InByb3h5aXAiLCJwYW5lbElQcyI6W119?ed=2560"
        }
      }
    },
    {
      "tag": "node_2286",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "port": 443,
          "users": [
            {
              "id": "106e36a6-b3cb-4672-9261-b033854a8072",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_2287",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "106e36a6-b3cb-4672-9261-b033854a8072",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_2288",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "path": "/eyJqdW5rIjoiQ0tITTVQUmR5emg0VkhVRiIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_2289",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "www.speedtest.net",
          "port": 443,
          "users": [
            {
              "id": "106e36a6-b3cb-4672-9261-b033854a8072",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_2290",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "106e36a6-b3cb-4672-9261-b033854a8072",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_2291",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "path": "/eyJqdW5rIjoiNVN2Tk41T21GaCIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_2292",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "104.21.2.69",
          "port": 443,
          "users": [
            {
              "id": "106e36a6-b3cb-4672-9261-b033854a8072",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_2293",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "106e36a6-b3cb-4672-9261-b033854a8072",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_2294",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "path": "/eyJqdW5rIjoicDFSSmR5TGZld3gxbXFsIiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_2295",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "172.67.128.220",
          "port": 443,
          "users": [
            {
              "id": "106e36a6-b3cb-4672-9261-b033854a8072",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_2296",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "106e36a6-b3cb-4672-9261-b033854a8072",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_2297",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "path": "/eyJqdW5rIjoiT0loaGNEc3Q2OFMiLCJwcm90b2NvbCI6InZsIiwibW9kZSI6InByb3h5aXAiLCJwYW5lbElQcyI6W119?ed=2560"
        }
      }
    },
    {
      "tag": "node_2298",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "[2606:4700:3037::ac43:80dc]",
          "port": 443,
          "users": [
            {
              "id": "106e36a6-b3cb-4672-9261-b033854a8072",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_2299",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "106e36a6-b3cb-4672-9261-b033854a8072",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_2300",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "path": "/eyJqdW5rIjoiOVdWUFZ4TzlDYXBMZEsiLCJwcm90b2NvbCI6InZsIiwibW9kZSI6InByb3h5aXAiLCJwYW5lbElQcyI6W119?ed=2560"
        }
      }
    },
    {
      "tag": "node_2301",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "[2606:4700:3034::6815:245]",
          "port": 443,
          "users": [
            {
              "id": "106e36a6-b3cb-4672-9261-b033854a8072",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_2302",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "106e36a6-b3cb-4672-9261-b033854a8072",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_2303",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "path": "/eyJqdW5rIjoibEdqZW14WEVsIiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_2304",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "port": 8443,
          "users": [
            {
              "id": "106e36a6-b3cb-4672-9261-b033854a8072",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_2305",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "106e36a6-b3cb-4672-9261-b033854a8072",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_2306",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "path": "/eyJqdW5rIjoiNnM1ZkJacjEzOSIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_2307",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "www.speedtest.net",
          "port": 8443,
          "users": [
            {
              "id": "106e36a6-b3cb-4672-9261-b033854a8072",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_2308",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "106e36a6-b3cb-4672-9261-b033854a8072",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_2309",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "path": "/eyJqdW5rIjoiRG5oMlBqWHVqNUdlM1U3TCIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_2310",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "104.21.2.69",
          "port": 8443,
          "users": [
            {
              "id": "106e36a6-b3cb-4672-9261-b033854a8072",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_2311",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "106e36a6-b3cb-4672-9261-b033854a8072",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_2312",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "path": "/eyJqdW5rIjoib0J6ZWoxNG5uTXciLCJwcm90b2NvbCI6InZsIiwibW9kZSI6InByb3h5aXAiLCJwYW5lbElQcyI6W119?ed=2560"
        }
      }
    },
    {
      "tag": "node_2313",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "172.67.128.220",
          "port": 8443,
          "users": [
            {
              "id": "106e36a6-b3cb-4672-9261-b033854a8072",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_2314",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "106e36a6-b3cb-4672-9261-b033854a8072",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_2315",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "path": "/eyJqdW5rIjoiMUtaODJtNGt3aCIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_2316",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "[2606:4700:3037::ac43:80dc]",
          "port": 8443,
          "users": [
            {
              "id": "106e36a6-b3cb-4672-9261-b033854a8072",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_2317",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "106e36a6-b3cb-4672-9261-b033854a8072",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_2318",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "path": "/eyJqdW5rIjoiZllGNmY4V2JVM29TQXdPIiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_2319",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "[2606:4700:3034::6815:245]",
          "port": 8443,
          "users": [
            {
              "id": "106e36a6-b3cb-4672-9261-b033854a8072",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_2320",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "106e36a6-b3cb-4672-9261-b033854a8072",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_2321",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "path": "/eyJqdW5rIjoicUdTYnJtT1BsMSIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_2322",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "port": 2096,
          "users": [
            {
              "id": "106e36a6-b3cb-4672-9261-b033854a8072",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_2323",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "106e36a6-b3cb-4672-9261-b033854a8072",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_2324",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "path": "/eyJqdW5rIjoidHRWRjlaMDFzVyIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_2325",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "www.speedtest.net",
          "port": 2096,
          "users": [
            {
              "id": "106e36a6-b3cb-4672-9261-b033854a8072",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_2326",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "106e36a6-b3cb-4672-9261-b033854a8072",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_2327",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "path": "/eyJqdW5rIjoiVUZWVm5UOXYwRGI0IiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_2328",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "104.21.2.69",
          "port": 2096,
          "users": [
            {
              "id": "106e36a6-b3cb-4672-9261-b033854a8072",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_2329",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "106e36a6-b3cb-4672-9261-b033854a8072",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_2330",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "path": "/eyJqdW5rIjoidm1kMTJBY0hRUE1QTyIsInByb3RvY29sIjoidmwiLCJtb2RlIjoicHJveHlpcCIsInBhbmVsSVBzIjpbXX0=?ed=2560"
        }
      }
    },
    {
      "tag": "node_2331",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "172.67.128.220",
          "port": 2096,
          "users": [
            {
              "id": "106e36a6-b3cb-4672-9261-b033854a8072",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_2332",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "106e36a6-b3cb-4672-9261-b033854a8072",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_2333",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "path": "/eyJqdW5rIjoiajJydWszZllack9JIiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_2334",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "[2606:4700:3037::ac43:80dc]",
          "port": 2096,
          "users": [
            {
              "id": "106e36a6-b3cb-4672-9261-b033854a8072",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_2335",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "106e36a6-b3cb-4672-9261-b033854a8072",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_2336",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "path": "/eyJqdW5rIjoiMW5maHFtUFkiLCJwcm90b2NvbCI6InZsIiwibW9kZSI6InByb3h5aXAiLCJwYW5lbElQcyI6W119?ed=2560"
        }
      }
    },
    {
      "tag": "node_2337",
      "protocol": "custom",
      "settings": {
        "raw": {
          "address": "[2606:4700:3034::6815:245]",
          "port": 2096,
          "users": [
            {
              "id": "106e36a6-b3cb-4672-9261-b033854a8072",
              "encryption": "none",
              "level": 8
            }
          ]
        }
      }
    },
    {
      "tag": "node_2338",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "",
            "port": 443,
            "users": [
              {
                "id": "106e36a6-b3cb-4672-9261-b033854a8072",
                "encryption": "none"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "node_2339",
      "protocol": "custom",
      "settings": {
        "raw": {
          "host": "mohammadaminasgari.mohammadamin1387.workers.dev",
          "path": "/eyJqdW5rIjoiWU5SZkNnZHhaIiwicHJvdG9jb2wiOiJ2bCIsIm1vZGUiOiJwcm94eWlwIiwicGFuZWxJUHMiOltdfQ==?ed=2560"
        }
      }
    },
    {
      "tag": "node_2340",
      "protocol": "custom",
      "settings": {
        "raw": {
          "inboundTag": [
            "socks-in"
          ],
          "port": 53,
          "outboundTag": "dns-out",
          "type": "field"
        }
      }
    },
    {
      "protocol": "freedom",
      "tag": "direct",
      "settings": {}
    },
    {
      "protocol": "blackhole",
      "tag": "block",
      "settings": {}
    }
  ],
  "routing": {
    "domainStrategy": "AsIs",
    "rules": [
      {
        "type": "field",
        "outboundTag": "auto_balancer",
        "network": "tcp,udp"
      }
    ],
    "balancers": [
      {
        "tag": "auto_balancer",
        "selector": [
          "node",
          "node_2",
          "node_3",
          "node_4",
          "node_5",
          "node_6",
          "node_7",
          "node_8",
          "node_9",
          "node_10",
          "node_11",
          "node_12",
          "node_13",
          "node_14",
          "node_15",
          "node_16",
          "node_17",
          "node_18",
          "node_19",
          "node_20",
          "node_21",
          "node_22",
          "node_23",
          "node_24",
          "node_25",
          "node_26",
          "node_27",
          "node_28",
          "node_29",
          "node_30",
          "node_31",
          "node_32",
          "node_33",
          "node_34",
          "node_35",
          "node_36",
          "node_37",
          "node_38",
          "node_39",
          "node_40",
          "node_41",
          "node_42",
          "node_43",
          "node_44",
          "node_45",
          "node_46",
          "node_47",
          "node_48",
          "node_49",
          "node_50",
          "node_51",
          "node_52",
          "node_53",
          "node_54",
          "node_55",
          "node_56",
          "node_57",
          "node_58",
          "node_59",
          "node_60",
          "node_61",
          "node_62",
          "node_63",
          "node_64",
          "node_65",
          "node_66",
          "node_67",
          "node_68",
          "node_69",
          "node_70",
          "node_71",
          "node_72",
          "node_73",
          "node_74",
          "node_75",
          "node_76",
          "node_77",
          "node_78",
          "node_79",
          "node_80",
          "node_81",
          "node_82",
          "node_83",
          "node_84",
          "node_85",
          "node_86",
          "node_87",
          "node_88",
          "node_89",
          "node_90",
          "node_91",
          "node_92",
          "node_93",
          "node_94",
          "node_95",
          "node_96",
          "node_97",
          "node_98",
          "node_99",
          "node_100",
          "node_101",
          "node_102",
          "node_103",
          "node_104",
          "node_105",
          "node_106",
          "node_107",
          "node_108",
          "node_109",
          "node_110",
          "node_111",
          "node_112",
          "node_113",
          "node_114",
          "node_115",
          "node_116",
          "node_117",
          "node_118",
          "node_119",
          "node_120",
          "node_121",
          "node_122",
          "node_123",
          "node_124",
          "node_125",
          "node_126",
          "node_127",
          "node_128",
          "node_129",
          "node_130",
          "node_131",
          "node_132",
          "node_133",
          "node_134",
          "node_135",
          "node_136",
          "node_137",
          "node_138",
          "node_139",
          "node_140",
          "node_141",
          "node_142",
          "node_143",
          "node_144",
          "node_145",
          "node_146",
          "node_147",
          "node_148",
          "node_149",
          "node_150",
          "node_151",
          "node_152",
          "node_153",
          "node_154",
          "node_155",
          "node_156",
          "node_157",
          "node_158",
          "node_159",
          "node_160",
          "node_161",
          "node_162",
          "node_163",
          "node_164",
          "node_165",
          "node_166",
          "node_167",
          "node_168",
          "node_169",
          "node_170",
          "node_171",
          "node_172",
          "node_173",
          "node_174",
          "node_175",
          "node_176",
          "node_177",
          "node_178",
          "node_179",
          "node_180",
          "node_181",
          "node_182",
          "node_183",
          "node_184",
          "node_185",
          "node_186",
          "node_187",
          "node_188",
          "node_189",
          "node_190",
          "node_191",
          "node_192",
          "node_193",
          "node_194",
          "node_195",
          "node_196",
          "node_197",
          "node_198",
          "node_199",
          "node_200",
          "node_201",
          "node_202",
          "node_203",
          "node_204",
          "node_205",
          "node_206",
          "node_207",
          "node_208",
          "node_209",
          "node_210",
          "node_211",
          "node_212",
          "node_213",
          "node_214",
          "node_215",
          "node_216",
          "node_217",
          "node_218",
          "node_219",
          "node_220",
          "node_221",
          "node_222",
          "node_223",
          "node_224",
          "node_225",
          "node_226",
          "node_227",
          "node_228",
          "node_229",
          "node_230",
          "node_231",
          "node_232",
          "node_233",
          "node_234",
          "node_235",
          "node_236",
          "node_237",
          "node_238",
          "node_239",
          "node_240",
          "node_241",
          "node_242",
          "node_243",
          "node_244",
          "node_245",
          "node_246",
          "node_247",
          "node_248",
          "node_249",
          "node_250",
          "node_251",
          "node_252",
          "node_253",
          "node_254",
          "node_255",
          "node_256",
          "node_257",
          "node_258",
          "node_259",
          "node_260",
          "node_261",
          "node_262",
          "node_263",
          "node_264",
          "node_265",
          "node_266",
          "node_267",
          "node_268",
          "node_269",
          "node_270",
          "node_271",
          "node_272",
          "node_273",
          "node_274",
          "node_275",
          "node_276",
          "node_277",
          "node_278",
          "node_279",
          "node_280",
          "node_281",
          "node_282",
          "node_283",
          "node_284",
          "node_285",
          "node_286",
          "node_287",
          "node_288",
          "node_289",
          "node_290",
          "node_291",
          "node_292",
          "node_293",
          "node_294",
          "node_295",
          "node_296",
          "node_297",
          "node_298",
          "node_299",
          "node_300",
          "node_301",
          "node_302",
          "node_303",
          "node_304",
          "node_305",
          "node_306",
          "node_307",
          "node_308",
          "node_309",
          "node_310",
          "node_311",
          "node_312",
          "node_313",
          "node_314",
          "node_315",
          "node_316",
          "node_317",
          "node_318",
          "node_319",
          "node_320",
          "node_321",
          "node_322",
          "node_323",
          "node_324",
          "node_325",
          "node_326",
          "node_327",
          "node_328",
          "node_329",
          "node_330",
          "node_331",
          "node_332",
          "node_333",
          "node_334",
          "node_335",
          "node_336",
          "node_337",
          "node_338",
          "node_339",
          "node_340",
          "node_341",
          "node_342",
          "node_343",
          "node_344",
          "node_345",
          "node_346",
          "node_347",
          "node_348",
          "node_349",
          "node_350",
          "node_351",
          "node_352",
          "node_353",
          "node_354",
          "node_355",
          "node_356",
          "node_357",
          "node_358",
          "node_359",
          "node_360",
          "node_361",
          "node_362",
          "node_363",
          "node_364",
          "node_365",
          "node_366",
          "node_367",
          "node_368",
          "node_369",
          "node_370",
          "node_371",
          "node_372",
          "node_373",
          "node_374",
          "node_375",
          "node_376",
          "node_377",
          "node_378",
          "node_379",
          "node_380",
          "node_381",
          "node_382",
          "node_383",
          "node_384",
          "node_385",
          "node_386",
          "node_387",
          "node_388",
          "node_389",
          "node_390",
          "node_391",
          "node_392",
          "node_393",
          "node_394",
          "node_395",
          "node_396",
          "node_397",
          "node_398",
          "node_399",
          "node_400",
          "node_401",
          "node_402",
          "node_403",
          "node_404",
          "node_405",
          "node_406",
          "node_407",
          "node_408",
          "node_409",
          "node_410",
          "node_411",
          "node_412",
          "node_413",
          "node_414",
          "node_415",
          "node_416",
          "node_417",
          "node_418",
          "node_419",
          "node_420",
          "node_421",
          "node_422",
          "node_423",
          "node_424",
          "node_425",
          "node_426",
          "node_427",
          "node_428",
          "node_429",
          "node_430",
          "node_431",
          "node_432",
          "node_433",
          "node_434",
          "node_435",
          "node_436",
          "node_437",
          "node_438",
          "node_439",
          "node_440",
          "node_441",
          "node_442",
          "node_443",
          "node_444",
          "node_445",
          "node_446",
          "node_447",
          "node_448",
          "node_449",
          "node_450",
          "node_451",
          "node_452",
          "node_453",
          "node_454",
          "node_455",
          "node_456",
          "node_457",
          "node_458",
          "node_459",
          "node_460",
          "node_461",
          "node_462",
          "node_463",
          "node_464",
          "node_465",
          "node_466",
          "node_467",
          "node_468",
          "node_469",
          "node_470",
          "node_471",
          "node_472",
          "node_473",
          "node_474",
          "node_475",
          "node_476",
          "node_477",
          "node_478",
          "node_479",
          "node_480",
          "node_481",
          "node_482",
          "node_483",
          "node_484",
          "node_485",
          "node_486",
          "node_487",
          "node_488",
          "node_489",
          "node_490",
          "node_491",
          "node_492",
          "node_493",
          "node_494",
          "node_495",
          "node_496",
          "node_497",
          "node_498",
          "node_499",
          "node_500",
          "node_501",
          "node_502",
          "node_503",
          "node_504",
          "node_505",
          "node_506",
          "node_507",
          "node_508",
          "node_509",
          "node_510",
          "node_511",
          "node_512",
          "node_513",
          "node_514",
          "node_515",
          "node_516",
          "node_517",
          "node_518",
          "node_519",
          "node_520",
          "node_521",
          "node_522",
          "node_523",
          "node_524",
          "node_525",
          "node_526",
          "node_527",
          "node_528",
          "node_529",
          "node_530",
          "node_531",
          "node_532",
          "node_533",
          "node_534",
          "node_535",
          "node_536",
          "node_537",
          "node_538",
          "node_539",
          "node_540",
          "node_541",
          "node_542",
          "node_543",
          "node_544",
          "node_545",
          "node_546",
          "node_547",
          "node_548",
          "node_549",
          "node_550",
          "node_551",
          "node_552",
          "node_553",
          "node_554",
          "node_555",
          "node_556",
          "node_557",
          "node_558",
          "node_559",
          "node_560",
          "node_561",
          "node_562",
          "node_563",
          "node_564",
          "node_565",
          "node_566",
          "node_567",
          "node_568",
          "node_569",
          "node_570",
          "node_571",
          "node_572",
          "node_573",
          "node_574",
          "node_575",
          "node_576",
          "node_577",
          "node_578",
          "node_579",
          "node_580",
          "node_581",
          "node_582",
          "node_583",
          "node_584",
          "node_585",
          "node_586",
          "node_587",
          "node_588",
          "node_589",
          "node_590",
          "node_591",
          "node_592",
          "node_593",
          "node_594",
          "node_595",
          "node_596",
          "node_597",
          "node_598",
          "node_599",
          "node_600",
          "node_601",
          "node_602",
          "node_603",
          "node_604",
          "node_605",
          "node_606",
          "node_607",
          "node_608",
          "node_609",
          "node_610",
          "node_611",
          "node_612",
          "node_613",
          "node_614",
          "node_615",
          "node_616",
          "node_617",
          "node_618",
          "node_619",
          "node_620",
          "node_621",
          "node_622",
          "node_623",
          "node_624",
          "node_625",
          "node_626",
          "node_627",
          "node_628",
          "node_629",
          "node_630",
          "node_631",
          "node_632",
          "node_633",
          "node_634",
          "node_635",
          "node_636",
          "node_637",
          "node_638",
          "node_639",
          "node_640",
          "node_641",
          "node_642",
          "node_643",
          "node_644",
          "node_645",
          "node_646",
          "node_647",
          "node_648",
          "node_649",
          "node_650",
          "node_651",
          "node_652",
          "node_653",
          "node_654",
          "node_655",
          "node_656",
          "node_657",
          "node_658",
          "node_659",
          "node_660",
          "node_661",
          "node_662",
          "node_663",
          "node_664",
          "node_665",
          "node_666",
          "node_667",
          "node_668",
          "node_669",
          "node_670",
          "node_671",
          "node_672",
          "node_673",
          "node_674",
          "node_675",
          "node_676",
          "node_677",
          "node_678",
          "node_679",
          "node_680",
          "node_681",
          "node_682",
          "node_683",
          "node_684",
          "node_685",
          "node_686",
          "node_687",
          "node_688",
          "node_689",
          "node_690",
          "node_691",
          "node_692",
          "node_693",
          "node_694",
          "node_695",
          "node_696",
          "node_697",
          "node_698",
          "node_699",
          "node_700",
          "node_701",
          "node_702",
          "node_703",
          "node_704",
          "node_705",
          "node_706",
          "node_707",
          "node_708",
          "node_709",
          "node_710",
          "node_711",
          "node_712",
          "node_713",
          "node_714",
          "node_715",
          "node_716",
          "node_717",
          "node_718",
          "node_719",
          "node_720",
          "node_721",
          "node_722",
          "node_723",
          "node_724",
          "node_725",
          "node_726",
          "node_727",
          "node_728",
          "node_729",
          "node_730",
          "node_731",
          "node_732",
          "node_733",
          "node_734",
          "node_735",
          "node_736",
          "node_737",
          "node_738",
          "node_739",
          "node_740",
          "node_741",
          "node_742",
          "node_743",
          "node_744",
          "node_745",
          "node_746",
          "node_747",
          "node_748",
          "node_749",
          "node_750",
          "node_751",
          "node_752",
          "node_753",
          "node_754",
          "node_755",
          "node_756",
          "node_757",
          "node_758",
          "node_759",
          "node_760",
          "node_761",
          "node_762",
          "node_763",
          "node_764",
          "node_765",
          "node_766",
          "node_767",
          "node_768",
          "node_769",
          "node_770",
          "node_771",
          "node_772",
          "node_773",
          "node_774",
          "node_775",
          "node_776",
          "node_777",
          "node_778",
          "node_779",
          "node_780",
          "node_781",
          "node_782",
          "node_783",
          "node_784",
          "node_785",
          "node_786",
          "node_787",
          "node_788",
          "node_789",
          "node_790",
          "node_791",
          "node_792",
          "node_793",
          "node_794",
          "node_795",
          "node_796",
          "node_797",
          "node_798",
          "node_799",
          "node_800",
          "node_801",
          "node_802",
          "node_803",
          "node_804",
          "node_805",
          "node_806",
          "node_807",
          "node_808",
          "node_809",
          "node_810",
          "node_811",
          "node_812",
          "node_813",
          "node_814",
          "node_815",
          "node_816",
          "node_817",
          "node_818",
          "node_819",
          "node_820",
          "node_821",
          "node_822",
          "node_823",
          "node_824",
          "node_825",
          "node_826",
          "node_827",
          "node_828",
          "node_829",
          "node_830",
          "node_831",
          "node_832",
          "node_833",
          "node_834",
          "node_835",
          "node_836",
          "node_837",
          "node_838",
          "node_839",
          "node_840",
          "node_841",
          "node_842",
          "node_843",
          "node_844",
          "node_845",
          "node_846",
          "node_847",
          "node_848",
          "node_849",
          "node_850",
          "node_851",
          "node_852",
          "node_853",
          "node_854",
          "node_855",
          "node_856",
          "node_857",
          "node_858",
          "node_859",
          "node_860",
          "node_861",
          "node_862",
          "node_863",
          "node_864",
          "node_865",
          "node_866",
          "node_867",
          "node_868",
          "node_869",
          "node_870",
          "node_871",
          "node_872",
          "node_873",
          "node_874",
          "node_875",
          "node_876",
          "node_877",
          "node_878",
          "node_879",
          "node_880",
          "node_881",
          "node_882",
          "node_883",
          "node_884",
          "node_885",
          "node_886",
          "node_887",
          "node_888",
          "node_889",
          "node_890",
          "node_891",
          "node_892",
          "node_893",
          "node_894",
          "node_895",
          "node_896",
          "node_897",
          "node_898",
          "node_899",
          "node_900",
          "node_901",
          "node_902",
          "node_903",
          "node_904",
          "node_905",
          "node_906",
          "node_907",
          "node_908",
          "node_909",
          "node_910",
          "node_911",
          "node_912",
          "node_913",
          "node_914",
          "node_915",
          "node_916",
          "node_917",
          "node_918",
          "node_919",
          "node_920",
          "node_921",
          "node_922",
          "node_923",
          "node_924",
          "node_925",
          "node_926",
          "node_927",
          "node_928",
          "node_929",
          "node_930",
          "node_931",
          "node_932",
          "node_933",
          "node_934",
          "node_935",
          "node_936",
          "node_937",
          "node_938",
          "node_939",
          "node_940",
          "node_941",
          "node_942",
          "node_943",
          "node_944",
          "node_945",
          "node_946",
          "node_947",
          "node_948",
          "node_949",
          "node_950",
          "node_951",
          "node_952",
          "node_953",
          "node_954",
          "node_955",
          "node_956",
          "node_957",
          "node_958",
          "node_959",
          "node_960",
          "node_961",
          "node_962",
          "node_963",
          "node_964",
          "node_965",
          "node_966",
          "node_967",
          "node_968",
          "node_969",
          "node_970",
          "node_971",
          "node_972",
          "node_973",
          "node_974",
          "node_975",
          "node_976",
          "node_977",
          "node_978",
          "node_979",
          "node_980",
          "node_981",
          "node_982",
          "node_983",
          "node_984",
          "node_985",
          "node_986",
          "node_987",
          "node_988",
          "node_989",
          "node_990",
          "node_991",
          "node_992",
          "node_993",
          "node_994",
          "node_995",
          "node_996",
          "node_997",
          "node_998",
          "node_999",
          "node_1000",
          "node_1001",
          "node_1002",
          "node_1003",
          "node_1004",
          "node_1005",
          "node_1006",
          "node_1007",
          "node_1008",
          "node_1009",
          "node_1010",
          "node_1011",
          "node_1012",
          "node_1013",
          "node_1014",
          "node_1015",
          "node_1016",
          "node_1017",
          "node_1018",
          "node_1019",
          "node_1020",
          "node_1021",
          "node_1022",
          "node_1023",
          "node_1024",
          "node_1025",
          "node_1026",
          "node_1027",
          "node_1028",
          "node_1029",
          "node_1030",
          "node_1031",
          "node_1032",
          "node_1033",
          "node_1034",
          "node_1035",
          "node_1036",
          "node_1037",
          "node_1038",
          "node_1039",
          "node_1040",
          "node_1041",
          "node_1042",
          "node_1043",
          "node_1044",
          "node_1045",
          "node_1046",
          "node_1047",
          "node_1048",
          "node_1049",
          "node_1050",
          "node_1051",
          "node_1052",
          "node_1053",
          "node_1054",
          "node_1055",
          "node_1056",
          "node_1057",
          "node_1058",
          "node_1059",
          "node_1060",
          "node_1061",
          "node_1062",
          "node_1063",
          "node_1064",
          "node_1065",
          "node_1066",
          "node_1067",
          "node_1068",
          "node_1069",
          "node_1070",
          "node_1071",
          "node_1072",
          "node_1073",
          "node_1074",
          "node_1075",
          "node_1076",
          "node_1077",
          "node_1078",
          "node_1079",
          "node_1080",
          "node_1081",
          "node_1082",
          "node_1083",
          "node_1084",
          "node_1085",
          "node_1086",
          "node_1087",
          "node_1088",
          "node_1089",
          "node_1090",
          "node_1091",
          "node_1092",
          "node_1093",
          "node_1094",
          "node_1095",
          "node_1096",
          "node_1097",
          "node_1098",
          "node_1099",
          "node_1100",
          "node_1101",
          "node_1102",
          "node_1103",
          "node_1104",
          "node_1105",
          "node_1106",
          "node_1107",
          "node_1108",
          "node_1109",
          "node_1110",
          "node_1111",
          "node_1112",
          "node_1113",
          "node_1114",
          "node_1115",
          "node_1116",
          "node_1117",
          "node_1118",
          "node_1119",
          "node_1120",
          "node_1121",
          "node_1122",
          "node_1123",
          "node_1124",
          "node_1125",
          "node_1126",
          "node_1127",
          "node_1128",
          "node_1129",
          "node_1130",
          "node_1131",
          "node_1132",
          "node_1133",
          "node_1134",
          "node_1135",
          "node_1136",
          "node_1137",
          "node_1138",
          "node_1139",
          "node_1140",
          "node_1141",
          "node_1142",
          "node_1143",
          "node_1144",
          "node_1145",
          "node_1146",
          "node_1147",
          "node_1148",
          "node_1149",
          "node_1150",
          "node_1151",
          "node_1152",
          "node_1153",
          "node_1154",
          "node_1155",
          "node_1156",
          "node_1157",
          "node_1158",
          "node_1159",
          "node_1160",
          "node_1161",
          "node_1162",
          "node_1163",
          "node_1164",
          "node_1165",
          "node_1166",
          "node_1167",
          "node_1168",
          "node_1169",
          "node_1170",
          "node_1171",
          "node_1172",
          "node_1173",
          "node_1174",
          "node_1175",
          "node_1176",
          "node_1177",
          "node_1178",
          "node_1179",
          "node_1180",
          "node_1181",
          "node_1182",
          "node_1183",
          "node_1184",
          "node_1185",
          "node_1186",
          "node_1187",
          "node_1188",
          "node_1189",
          "node_1190",
          "node_1191",
          "node_1192",
          "node_1193",
          "node_1194",
          "node_1195",
          "node_1196",
          "node_1197",
          "node_1198",
          "node_1199",
          "node_1200",
          "node_1201",
          "node_1202",
          "node_1203",
          "node_1204",
          "node_1205",
          "node_1206",
          "node_1207",
          "node_1208",
          "node_1209",
          "node_1210",
          "node_1211",
          "node_1212",
          "node_1213",
          "node_1214",
          "node_1215",
          "node_1216",
          "node_1217",
          "node_1218",
          "node_1219",
          "node_1220",
          "node_1221",
          "node_1222",
          "node_1223",
          "node_1224",
          "node_1225",
          "node_1226",
          "node_1227",
          "node_1228",
          "node_1229",
          "node_1230",
          "node_1231",
          "node_1232",
          "node_1233",
          "node_1234",
          "node_1235",
          "node_1236",
          "node_1237",
          "node_1238",
          "node_1239",
          "node_1240",
          "node_1241",
          "node_1242",
          "node_1243",
          "node_1244",
          "node_1245",
          "node_1246",
          "node_1247",
          "node_1248",
          "node_1249",
          "node_1250",
          "node_1251",
          "node_1252",
          "node_1253",
          "node_1254",
          "node_1255",
          "node_1256",
          "node_1257",
          "node_1258",
          "node_1259",
          "node_1260",
          "node_1261",
          "node_1262",
          "node_1263",
          "node_1264",
          "node_1265",
          "node_1266",
          "node_1267",
          "node_1268",
          "node_1269",
          "node_1270",
          "node_1271",
          "node_1272",
          "node_1273",
          "node_1274",
          "node_1275",
          "node_1276",
          "node_1277",
          "node_1278",
          "node_1279",
          "node_1280",
          "node_1281",
          "node_1282",
          "node_1283",
          "node_1284",
          "node_1285",
          "node_1286",
          "node_1287",
          "node_1288",
          "node_1289",
          "node_1290",
          "node_1291",
          "node_1292",
          "node_1293",
          "node_1294",
          "node_1295",
          "node_1296",
          "node_1297",
          "node_1298",
          "node_1299",
          "node_1300",
          "node_1301",
          "node_1302",
          "node_1303",
          "node_1304",
          "node_1305",
          "node_1306",
          "node_1307",
          "node_1308",
          "node_1309",
          "node_1310",
          "node_1311",
          "node_1312",
          "node_1313",
          "node_1314",
          "node_1315",
          "node_1316",
          "node_1317",
          "node_1318",
          "node_1319",
          "node_1320",
          "node_1321",
          "node_1322",
          "node_1323",
          "node_1324",
          "node_1325",
          "node_1326",
          "node_1327",
          "node_1328",
          "node_1329",
          "node_1330",
          "node_1331",
          "node_1332",
          "node_1333",
          "node_1334",
          "node_1335",
          "node_1336",
          "node_1337",
          "node_1338",
          "node_1339",
          "node_1340",
          "node_1341",
          "node_1342",
          "node_1343",
          "node_1344",
          "node_1345",
          "node_1346",
          "node_1347",
          "node_1348",
          "node_1349",
          "node_1350",
          "node_1351",
          "node_1352",
          "node_1353",
          "node_1354",
          "node_1355",
          "node_1356",
          "node_1357",
          "node_1358",
          "node_1359",
          "node_1360",
          "node_1361",
          "node_1362",
          "node_1363",
          "node_1364",
          "node_1365",
          "node_1366",
          "node_1367",
          "node_1368",
          "node_1369",
          "node_1370",
          "node_1371",
          "node_1372",
          "node_1373",
          "node_1374",
          "node_1375",
          "node_1376",
          "node_1377",
          "node_1378",
          "node_1379",
          "node_1380",
          "node_1381",
          "node_1382",
          "node_1383",
          "node_1384",
          "node_1385",
          "node_1386",
          "node_1387",
          "node_1388",
          "node_1389",
          "node_1390",
          "node_1391",
          "node_1392",
          "node_1393",
          "node_1394",
          "node_1395",
          "node_1396",
          "node_1397",
          "node_1398",
          "node_1399",
          "node_1400",
          "node_1401",
          "node_1402",
          "node_1403",
          "node_1404",
          "node_1405",
          "node_1406",
          "node_1407",
          "node_1408",
          "node_1409",
          "node_1410",
          "node_1411",
          "node_1412",
          "node_1413",
          "node_1414",
          "node_1415",
          "node_1416",
          "node_1417",
          "node_1418",
          "node_1419",
          "node_1420",
          "node_1421",
          "node_1422",
          "node_1423",
          "node_1424",
          "node_1425",
          "node_1426",
          "node_1427",
          "node_1428",
          "node_1429",
          "node_1430",
          "node_1431",
          "node_1432",
          "node_1433",
          "node_1434",
          "node_1435",
          "node_1436",
          "node_1437",
          "node_1438",
          "node_1439",
          "node_1440",
          "node_1441",
          "node_1442",
          "node_1443",
          "node_1444",
          "node_1445",
          "node_1446",
          "node_1447",
          "node_1448",
          "node_1449",
          "node_1450",
          "node_1451",
          "node_1452",
          "node_1453",
          "node_1454",
          "node_1455",
          "node_1456",
          "node_1457",
          "node_1458",
          "node_1459",
          "node_1460",
          "node_1461",
          "node_1462",
          "node_1463",
          "node_1464",
          "node_1465",
          "node_1466",
          "node_1467",
          "node_1468",
          "node_1469",
          "node_1470",
          "node_1471",
          "node_1472",
          "node_1473",
          "node_1474",
          "node_1475",
          "node_1476",
          "node_1477",
          "node_1478",
          "node_1479",
          "node_1480",
          "node_1481",
          "node_1482",
          "node_1483",
          "node_1484",
          "node_1485",
          "node_1486",
          "node_1487",
          "node_1488",
          "node_1489",
          "node_1490",
          "node_1491",
          "node_1492",
          "node_1493",
          "node_1494",
          "node_1495",
          "node_1496",
          "node_1497",
          "node_1498",
          "node_1499",
          "node_1500",
          "node_1501",
          "node_1502",
          "node_1503",
          "node_1504",
          "node_1505",
          "node_1506",
          "node_1507",
          "node_1508",
          "node_1509",
          "node_1510",
          "node_1511",
          "node_1512",
          "node_1513",
          "node_1514",
          "node_1515",
          "node_1516",
          "node_1517",
          "node_1518",
          "node_1519",
          "node_1520",
          "node_1521",
          "node_1522",
          "node_1523",
          "node_1524",
          "node_1525",
          "node_1526",
          "node_1527",
          "node_1528",
          "node_1529",
          "node_1530",
          "node_1531",
          "node_1532",
          "node_1533",
          "node_1534",
          "node_1535",
          "node_1536",
          "node_1537",
          "node_1538",
          "node_1539",
          "node_1540",
          "node_1541",
          "node_1542",
          "node_1543",
          "node_1544",
          "node_1545",
          "node_1546",
          "node_1547",
          "node_1548",
          "node_1549",
          "node_1550",
          "node_1551",
          "node_1552",
          "node_1553",
          "node_1554",
          "node_1555",
          "node_1556",
          "node_1557",
          "node_1558",
          "node_1559",
          "node_1560",
          "node_1561",
          "node_1562",
          "node_1563",
          "node_1564",
          "node_1565",
          "node_1566",
          "node_1567",
          "node_1568",
          "node_1569",
          "node_1570",
          "node_1571",
          "node_1572",
          "node_1573",
          "node_1574",
          "node_1575",
          "node_1576",
          "node_1577",
          "node_1578",
          "node_1579",
          "node_1580",
          "node_1581",
          "node_1582",
          "node_1583",
          "node_1584",
          "node_1585",
          "node_1586",
          "node_1587",
          "node_1588",
          "node_1589",
          "node_1590",
          "node_1591",
          "node_1592",
          "node_1593",
          "node_1594",
          "node_1595",
          "node_1596",
          "node_1597",
          "node_1598",
          "node_1599",
          "node_1600",
          "node_1601",
          "node_1602",
          "node_1603",
          "node_1604",
          "node_1605",
          "node_1606",
          "node_1607",
          "node_1608",
          "node_1609",
          "node_1610",
          "node_1611",
          "node_1612",
          "node_1613",
          "node_1614",
          "node_1615",
          "node_1616",
          "node_1617",
          "node_1618",
          "node_1619",
          "node_1620",
          "node_1621",
          "node_1622",
          "node_1623",
          "node_1624",
          "node_1625",
          "node_1626",
          "node_1627",
          "node_1628",
          "node_1629",
          "node_1630",
          "node_1631",
          "node_1632",
          "node_1633",
          "node_1634",
          "node_1635",
          "node_1636",
          "node_1637",
          "node_1638",
          "node_1639",
          "node_1640",
          "node_1641",
          "node_1642",
          "node_1643",
          "node_1644",
          "node_1645",
          "node_1646",
          "node_1647",
          "node_1648",
          "node_1649",
          "node_1650",
          "node_1651",
          "node_1652",
          "node_1653",
          "node_1654",
          "node_1655",
          "node_1656",
          "node_1657",
          "node_1658",
          "node_1659",
          "node_1660",
          "node_1661",
          "node_1662",
          "node_1663",
          "node_1664",
          "node_1665",
          "node_1666",
          "node_1667",
          "node_1668",
          "node_1669",
          "node_1670",
          "node_1671",
          "node_1672",
          "node_1673",
          "node_1674",
          "node_1675",
          "node_1676",
          "node_1677",
          "node_1678",
          "node_1679",
          "node_1680",
          "node_1681",
          "node_1682",
          "node_1683",
          "node_1684",
          "node_1685",
          "node_1686",
          "node_1687",
          "node_1688",
          "node_1689",
          "node_1690",
          "node_1691",
          "node_1692",
          "node_1693",
          "node_1694",
          "node_1695",
          "node_1696",
          "node_1697",
          "node_1698",
          "node_1699",
          "node_1700",
          "node_1701",
          "node_1702",
          "node_1703",
          "node_1704",
          "node_1705",
          "node_1706",
          "node_1707",
          "node_1708",
          "node_1709",
          "node_1710",
          "node_1711",
          "node_1712",
          "node_1713",
          "node_1714",
          "node_1715",
          "node_1716",
          "node_1717",
          "node_1718",
          "node_1719",
          "node_1720",
          "node_1721",
          "node_1722",
          "node_1723",
          "node_1724",
          "node_1725",
          "node_1726",
          "node_1727",
          "node_1728",
          "node_1729",
          "node_1730",
          "node_1731",
          "node_1732",
          "node_1733",
          "node_1734",
          "node_1735",
          "node_1736",
          "node_1737",
          "node_1738",
          "node_1739",
          "node_1740",
          "node_1741",
          "node_1742",
          "node_1743",
          "node_1744",
          "node_1745",
          "node_1746",
          "node_1747",
          "node_1748",
          "node_1749",
          "node_1750",
          "node_1751",
          "node_1752",
          "node_1753",
          "node_1754",
          "node_1755",
          "node_1756",
          "node_1757",
          "node_1758",
          "node_1759",
          "node_1760",
          "node_1761",
          "node_1762",
          "node_1763",
          "node_1764",
          "node_1765",
          "node_1766",
          "node_1767",
          "node_1768",
          "node_1769",
          "node_1770",
          "node_1771",
          "node_1772",
          "node_1773",
          "node_1774",
          "node_1775",
          "node_1776",
          "node_1777",
          "node_1778",
          "node_1779",
          "node_1780",
          "node_1781",
          "node_1782",
          "node_1783",
          "node_1784",
          "node_1785",
          "node_1786",
          "node_1787",
          "node_1788",
          "node_1789",
          "node_1790",
          "node_1791",
          "node_1792",
          "node_1793",
          "node_1794",
          "node_1795",
          "node_1796",
          "node_1797",
          "node_1798",
          "node_1799",
          "node_1800",
          "node_1801",
          "node_1802",
          "node_1803",
          "node_1804",
          "node_1805",
          "node_1806",
          "node_1807",
          "node_1808",
          "node_1809",
          "node_1810",
          "node_1811",
          "node_1812",
          "node_1813",
          "node_1814",
          "node_1815",
          "node_1816",
          "node_1817",
          "node_1818",
          "node_1819",
          "node_1820",
          "node_1821",
          "node_1822",
          "node_1823",
          "node_1824",
          "node_1825",
          "node_1826",
          "node_1827",
          "node_1828",
          "node_1829",
          "node_1830",
          "node_1831",
          "node_1832",
          "node_1833",
          "node_1834",
          "node_1835",
          "node_1836",
          "node_1837",
          "node_1838",
          "node_1839",
          "node_1840",
          "node_1841",
          "node_1842",
          "node_1843",
          "node_1844",
          "node_1845",
          "node_1846",
          "node_1847",
          "node_1848",
          "node_1849",
          "node_1850",
          "node_1851",
          "node_1852",
          "node_1853",
          "node_1854",
          "node_1855",
          "node_1856",
          "node_1857",
          "node_1858",
          "node_1859",
          "node_1860",
          "node_1861",
          "node_1862",
          "node_1863",
          "node_1864",
          "node_1865",
          "node_1866",
          "node_1867",
          "node_1868",
          "node_1869",
          "node_1870",
          "node_1871",
          "node_1872",
          "node_1873",
          "node_1874",
          "node_1875",
          "node_1876",
          "node_1877",
          "node_1878",
          "node_1879",
          "node_1880",
          "node_1881",
          "node_1882",
          "node_1883",
          "node_1884",
          "node_1885",
          "node_1886",
          "node_1887",
          "node_1888",
          "node_1889",
          "node_1890",
          "node_1891",
          "node_1892",
          "node_1893",
          "node_1894",
          "node_1895",
          "node_1896",
          "node_1897",
          "node_1898",
          "node_1899",
          "node_1900",
          "node_1901",
          "node_1902",
          "node_1903",
          "node_1904",
          "node_1905",
          "node_1906",
          "node_1907",
          "node_1908",
          "node_1909",
          "node_1910",
          "node_1911",
          "node_1912",
          "node_1913",
          "node_1914",
          "node_1915",
          "node_1916",
          "node_1917",
          "node_1918",
          "node_1919",
          "node_1920",
          "node_1921",
          "node_1922",
          "node_1923",
          "node_1924",
          "node_1925",
          "node_1926",
          "node_1927",
          "node_1928",
          "node_1929",
          "node_1930",
          "node_1931",
          "node_1932",
          "node_1933",
          "node_1934",
          "node_1935",
          "node_1936",
          "node_1937",
          "node_1938",
          "node_1939",
          "node_1940",
          "node_1941",
          "node_1942",
          "node_1943",
          "node_1944",
          "node_1945",
          "node_1946",
          "node_1947",
          "node_1948",
          "node_1949",
          "node_1950",
          "node_1951",
          "node_1952",
          "node_1953",
          "node_1954",
          "node_1955",
          "node_1956",
          "node_1957",
          "node_1958",
          "node_1959",
          "node_1960",
          "node_1961",
          "node_1962",
          "node_1963",
          "node_1964",
          "node_1965",
          "node_1966",
          "node_1967",
          "node_1968",
          "node_1969",
          "node_1970",
          "node_1971",
          "node_1972",
          "node_1973",
          "node_1974",
          "node_1975",
          "node_1976",
          "node_1977",
          "node_1978",
          "node_1979",
          "node_1980",
          "node_1981",
          "node_1982",
          "node_1983",
          "node_1984",
          "node_1985",
          "node_1986",
          "node_1987",
          "node_1988",
          "node_1989",
          "node_1990",
          "node_1991",
          "node_1992",
          "node_1993",
          "node_1994",
          "node_1995",
          "node_1996",
          "node_1997",
          "node_1998",
          "node_1999",
          "node_2000",
          "node_2001",
          "node_2002",
          "node_2003",
          "node_2004",
          "node_2005",
          "node_2006",
          "node_2007",
          "node_2008",
          "node_2009",
          "node_2010",
          "node_2011",
          "node_2012",
          "node_2013",
          "node_2014",
          "node_2015",
          "node_2016",
          "node_2017",
          "node_2018",
          "node_2019",
          "node_2020",
          "node_2021",
          "node_2022",
          "node_2023",
          "node_2024",
          "node_2025",
          "node_2026",
          "node_2027",
          "node_2028",
          "node_2029",
          "node_2030",
          "node_2031",
          "node_2032",
          "node_2033",
          "node_2034",
          "node_2035",
          "node_2036",
          "node_2037",
          "node_2038",
          "node_2039",
          "node_2040",
          "node_2041",
          "node_2042",
          "node_2043",
          "node_2044",
          "node_2045",
          "node_2046",
          "node_2047",
          "node_2048",
          "node_2049",
          "node_2050",
          "node_2051",
          "node_2052",
          "node_2053",
          "node_2054",
          "node_2055",
          "node_2056",
          "node_2057",
          "node_2058",
          "node_2059",
          "node_2060",
          "node_2061",
          "node_2062",
          "node_2063",
          "node_2064",
          "node_2065",
          "node_2066",
          "node_2067",
          "node_2068",
          "node_2069",
          "node_2070",
          "node_2071",
          "node_2072",
          "node_2073",
          "node_2074",
          "node_2075",
          "node_2076",
          "node_2077",
          "node_2078",
          "node_2079",
          "node_2080",
          "node_2081",
          "node_2082",
          "node_2083",
          "node_2084",
          "node_2085",
          "node_2086",
          "node_2087",
          "node_2088",
          "node_2089",
          "node_2090",
          "node_2091",
          "node_2092",
          "node_2093",
          "node_2094",
          "node_2095",
          "node_2096",
          "node_2097",
          "node_2098",
          "node_2099",
          "node_2100",
          "node_2101",
          "node_2102",
          "node_2103",
          "node_2104",
          "node_2105",
          "node_2106",
          "node_2107",
          "node_2108",
          "node_2109",
          "node_2110",
          "node_2111",
          "node_2112",
          "node_2113",
          "node_2114",
          "node_2115",
          "node_2116",
          "node_2117",
          "node_2118",
          "node_2119",
          "node_2120",
          "node_2121",
          "node_2122",
          "node_2123",
          "node_2124",
          "node_2125",
          "node_2126",
          "node_2127",
          "node_2128",
          "node_2129",
          "node_2130",
          "node_2131",
          "node_2132",
          "node_2133",
          "node_2134",
          "node_2135",
          "node_2136",
          "node_2137",
          "node_2138",
          "node_2139",
          "node_2140",
          "node_2141",
          "node_2142",
          "node_2143",
          "node_2144",
          "node_2145",
          "node_2146",
          "node_2147",
          "node_2148",
          "node_2149",
          "node_2150",
          "node_2151",
          "node_2152",
          "node_2153",
          "node_2154",
          "node_2155",
          "node_2156",
          "node_2157",
          "node_2158",
          "node_2159",
          "node_2160",
          "node_2161",
          "node_2162",
          "node_2163",
          "node_2164",
          "node_2165",
          "node_2166",
          "node_2167",
          "node_2168",
          "node_2169",
          "node_2170",
          "node_2171",
          "node_2172",
          "node_2173",
          "node_2174",
          "node_2175",
          "node_2176",
          "node_2177",
          "node_2178",
          "node_2179",
          "node_2180",
          "node_2181",
          "node_2182",
          "node_2183",
          "node_2184",
          "node_2185",
          "node_2186",
          "node_2187",
          "node_2188",
          "node_2189",
          "node_2190",
          "node_2191",
          "node_2192",
          "node_2193",
          "node_2194",
          "node_2195",
          "node_2196",
          "node_2197",
          "node_2198",
          "node_2199",
          "node_2200",
          "node_2201",
          "node_2202",
          "node_2203",
          "node_2204",
          "node_2205",
          "node_2206",
          "node_2207",
          "node_2208",
          "node_2209",
          "node_2210",
          "node_2211",
          "node_2212",
          "node_2213",
          "node_2214",
          "node_2215",
          "node_2216",
          "node_2217",
          "node_2218",
          "node_2219",
          "node_2220",
          "node_2221",
          "node_2222",
          "node_2223",
          "node_2224",
          "node_2225",
          "node_2226",
          "node_2227",
          "node_2228",
          "node_2229",
          "node_2230",
          "node_2231",
          "node_2232",
          "node_2233",
          "node_2234",
          "node_2235",
          "node_2236",
          "node_2237",
          "node_2238",
          "node_2239",
          "node_2240",
          "node_2241",
          "node_2242",
          "node_2243",
          "node_2244",
          "node_2245",
          "node_2246",
          "node_2247",
          "node_2248",
          "node_2249",
          "node_2250",
          "node_2251",
          "node_2252",
          "node_2253",
          "node_2254",
          "node_2255",
          "node_2256",
          "node_2257",
          "node_2258",
          "node_2259",
          "node_2260",
          "node_2261",
          "node_2262",
          "node_2263",
          "node_2264",
          "node_2265",
          "node_2266",
          "node_2267",
          "node_2268",
          "node_2269",
          "node_2270",
          "node_2271",
          "node_2272",
          "node_2273",
          "node_2274",
          "node_2275",
          "node_2276",
          "node_2277",
          "node_2278",
          "node_2279",
          "node_2280",
          "node_2281",
          "node_2282",
          "node_2283",
          "node_2284",
          "node_2285",
          "node_2286",
          "node_2287",
          "node_2288",
          "node_2289",
          "node_2290",
          "node_2291",
          "node_2292",
          "node_2293",
          "node_2294",
          "node_2295",
          "node_2296",
          "node_2297",
          "node_2298",
          "node_2299",
          "node_2300",
          "node_2301",
          "node_2302",
          "node_2303",
          "node_2304",
          "node_2305",
          "node_2306",
          "node_2307",
          "node_2308",
          "node_2309",
          "node_2310",
          "node_2311",
          "node_2312",
          "node_2313",
          "node_2314",
          "node_2315",
          "node_2316",
          "node_2317",
          "node_2318",
          "node_2319",
          "node_2320",
          "node_2321",
          "node_2322",
          "node_2323",
          "node_2324",
          "node_2325",
          "node_2326",
          "node_2327",
          "node_2328",
          "node_2329",
          "node_2330",
          "node_2331",
          "node_2332",
          "node_2333",
          "node_2334",
          "node_2335",
          "node_2336",
          "node_2337",
          "node_2338",
          "node_2339",
          "node_2340"
        ],
        "strategy": "leastPing"
      }
    ]
  }
}
