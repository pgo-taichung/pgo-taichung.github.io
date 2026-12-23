---
title: "主打優惠"
type: "promotions"
layout: "single"

# Banner 設定：可填 banners 清單（多張每 3 秒自動切換；1 張固定顯示）；若只填下方 hero_image 也可正常顯示
banners:
  - enable: true
    image_desktop: "promo_banner_pc.webp"
    image_mobile: "promo_banner_mb.webp"
    alt: "主打優惠"

hero_image_desktop: "promo_banner_pc.webp"
hero_image_mobile: "promo_banner_mb.webp"

# 主系列與各車款優惠設定（enable: false 可控制主系列或單一車款是否顯示；intro_url 可控制車款介紹連結）
series:
  - id: "jbubu"
    name: "Jbubu"
    enable: true
    models:
      - name: "Jbubu115"
        enable: true
        intro_url: "models/jbubu/"
        colors:
          - name: "爵士藍 (亮光)"
            color: "#4C829E"
            image: "jbubu 115 blue.webp"
          - name: "墨檀灰 (消光)"
            color: "#2B3236"
            image: "jbubu 115 black.webp"
          - name: "小山園抹茶 (亮光)"
            color: "#879967"
            image: "jbubu 115 green.webp"
          - name: "栗子蒙布朗 (亮光)"
            color: "#DEBA99"
            image: "jbubu 115 milktea.webp"
          - name: "雲朵白乳酪 (消光)"
            color: "#D6CBC1"
            image: "jbubu 115 white.webp"
          - name: "蜜桃舒芙蕾 (消光)"
            color: "#EBA0BA"
            image: "jbubu 115 pink.webp"
        promo_markdown: |
          * 現金購送 <span class="ho-accent">$</span> <span class="hl-accent">3,000</span> ＋ <span class="ho-accent">$</span> <span class="hl-accent">2,000</span> 購車金
          * 再加碼送 <span class="hl-accent">左右保桿組</span>
          * 另可分 12 / 24 / 36 期

      - name: "Jbubu125"
        enable: true
        intro_url: "models/jbubu/"
        colors:
          - name: "古馳灰"
            color: "#050505"
            image: "jbubu 125 black.webp"
          - name: "深暖灰"
            color: "#D4B78A"
            image: "jbubu 125 wgray.webp"
          - name: "溫灰"
            color: "#9A9DA6"
            image: "jbubu 125 gray.webp"
        promo_markdown: |
          * 現金購送 <span class="ho-accent">$</span> <span class="hl-accent">4,000</span> ＋ <span class="ho-accent">$</span> <span class="hl-accent">2,000</span> 購車金
          * 再加碼送 <span class="hl-accent">左右保桿組</span>
          * 另可分 12 / 24 / 36 期

  - id: "isavr"
    name: "isavR"
    enable: true
    models:
      - name: "isavR 125"
        enable: true
        intro_url: "models/isavr/"
        colors:
          - name: "流光鈦 (消光)"
            color: "#BFBBB4"
            image: "isavr 125 tai.webp"
          - name: "復古藍 (亮光)"
            color: "#687B94"
            image: "isavr 125 antiblue.webp"
          - name: "炫亮白 (亮光)"
            color: "#B5AEAE"
            image: "isavr 125 white.webp"
          - name: "暗霧灰 (消光)"
            color: "#595B61"
            image: "isavr 125 gray.webp"
          - name: "月夜藍 (消光)"
            color: "#4B64D6"
            image: "isavr 125 blue.webp"
        promo_markdown: |
          * 現金購送 <span class="ho-accent">$</span> <span class="hl-accent">15,000</span> ＋ <span class="ho-accent">$</span> <span class="hl-accent">6,000</span> 購車金
          * 另可分 12 / 24 / 36 期

      - name: "isavR 150"
        enable: true
        intro_url: "models/isavr/"
        colors:
          - name: "流光鈦"
            color: "#b4b3ac"
            image: "isavr 150 tai.webp"
          - name: "復古藍"
            color: "#205778"
            image: "isavr 150 antiblue.webp"
          - name: "香檳粉金"
            color: "#D6C3D4"
            image: "isavr 150 rose.webp"
          - name: "搖滾黑"
            color: "#030202"
            image: "isavr 150 black.webp"
        promo_markdown: |
          * 現金購送 <span class="ho-accent">$</span> <span class="hl-accent">15,000</span> ＋ <span class="ho-accent">$</span> <span class="hl-accent">10,000</span> 購車金
          * 另可分 12 / 24 / 36 期



  - id: "spring"
    name: "Spring"
    enable: true
    models:
      - name: "Spring CBS"
        enable: true
        intro_url: "models/spring/"
        colors:
          - name: "魅影白"
            color: "#D6CBC1"
            image: "spring white.webp"
          - name: "深暖灰"
            color: "#DEBA99"
            image: "spring wgray.webp"
          - name: "古馳黑"
            color: "#2B3236"
            image: "spring black.webp"
          - name: "格雷灰"
            color: "#D4B78A"
            image: "spring gray.webp"
        promo_markdown: |
          * 現金購送 <span class="ho-accent">$</span> <span class="hl-accent">6,000</span> ＋ <span class="ho-accent">$</span> <span class="hl-accent">2,000</span> 購車金
          * 再加碼送 <span class="hl-accent">左右保桿組</span>
          * 另可分 12 / 24 / 36 期        

      - name: "Spring TCS"
        enable: true
        intro_url: "models/spring/"
        colors:
          - name: "魅影白"
            color: "#D6CBC1"
            image: "spring white.webp"
          - name: "深暖灰"
            color: "#DEBA99"
            image: "spring wgray.webp"
          - name: "古馳黑"
            color: "#2B3236"
            image: "spring black.webp"
          - name: "格雷灰"
            color: "#D4B78A"
            image: "spring gray.webp"
        promo_markdown: |
          * 現金購送 <span class="ho-accent">$</span> <span class="hl-accent">6,000</span> ＋ <span class="ho-accent">$</span> <span class="hl-accent">2,000</span> 購車金
          * 再加碼送 <span class="hl-accent">左右保桿組</span>
          * 另可分 12 / 24 / 36 期       
  - id: "tig"
    name: "TIG"
    enable: false
    models:
      - name: "TIG 侵略版"
        enable: true
        intro_url: "models/tig/"
        colors:
          - name: "炫亮白"
            color: "#B5AEAE"
            image: "tig agra white.webp"
          - name: "古馳黑"
            color: "#030202"
            image: "tig agra black.webp"
        promo_markdown: |
          * 現金購送 <span class="ho-accent">$</span> <span class="hl-accent">3,000</span> 加油金
          * 另可分 12 / 24 / 36 期       

      - name: "TIG DC Lline"
        enable: false
        intro_url: "models/tig/"
        colors:
          - name: "炫亮白"
            color: "#B5AEAE"
            image: "tig dcwhite.webp"
        promo_markdown: |
          * 現金購送 <span class="ho-accent">$</span> <span class="hl-accent">3,000</span> 加油金
          * 另可分 12 / 24 / 36 期     

  - id: "tigra"
    name: "TIGRA"
    enable: false
    models:
      - name: "TIGRA 白牌"
        enable: true
        intro_url: "models/tigra/"
        colors:
          - name: "卡鉗藍"
            color: "#2A4CBD"
            image: "tigra blue.webp"
        promo_markdown: |
          * 現金購送 <span class="ho-accent">$</span> <span class="hl-accent">8,000</span>
          * 另可分 12 / 24 / 36 期       

      - name: "TIGRA 黃牌"
        enable: true
        intro_url: "models/tigra/"
        colors:
          - name: "炫亮白"
            color: "#B5AEAE"
            image: "tigra white.webp"
          - name: "海霧藍"
            color: "#666A7A"
            image: "tigra gray.webp"
        promo_markdown: |
          * 現金購送 <span class="ho-accent">$</span> <span class="hl-accent">8,000</span>
          * 另可分 12 / 24 / 36 期      
---
