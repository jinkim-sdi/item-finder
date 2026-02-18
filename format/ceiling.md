# Ceiling Metadata Schema (Final Version)

## Table Definition

```sql
CREATE TABLE IF NOT EXISTS public.t_shopping_product_concept_ceiling_meta (
  product_concept_id bigint PRIMARY KEY
    REFERENCES public.t_shopping_product_concepts(id) ON DELETE CASCADE,

  material_type text NOT NULL,        -- Large material category
  ceiling_form  text NOT NULL,        -- Structural ceiling form
  tone          text NOT NULL,        -- Brightness + warmth direction
  color_family  text NULL,            -- Color family (optional)

  lighting_strategy text[] NULL,      -- Lighting integration methods (multiple allowed)
  room_type     text[] NULL,          -- Target room types (multiple allowed)

  why_it_works  text NOT NULL,        -- Why this ceiling works for the concept
  styling_tip   text NULL,            -- Styling suggestion
  pro_move      text NULL,            -- Designer expert tip

  image_url     text NULL,            -- Product image URL
  lifestyle_image_url text NULL,      -- Lifestyle / installed reference image URL

  created_at timestamptz NOT NULL DEFAULT now(),
  updated_at timestamptz NOT NULL DEFAULT now()
);
```

---

# Property Definitions & Allowed Values

---

## 1. material_type (NOT NULL)

**Description:**

High-level material category for the ceiling finish.

**Allowed Values (recommended):**

```
plaster
drywall
wood
metal
acoustic_panel
stretch_ceiling
concrete
```

### Meaning

- `plaster` — Smooth plaster / skim coat ceiling (미장 마감 / 회반죽 마감. 천장에 석고나 모르타르를 발라서 매끈하게 마감. 이음매가 거의 없어 깔끔하고 고급스러운 느낌. 곡면 표현 가능.)
- `drywall` — Standard gypsum board ceiling (석고보드 천장. 가장 일반적인 천장 마감. 철골 프레임 위에 석고보드를 붙이고 도장 마감. 공사비가 비교적 저렴하고 시공이 쉬움.)
- `wood` — Wood panel, plank, slat systems (목재 천장 마감. 루버, 합판, 원목 패널 등 다양한 형태. 따뜻하고 자연스러운 분위기. 흡음 효과 일부 있음.)
- `metal` — Aluminum or metal ceiling panels (금속 천장. 알루미늄, 스틸 패널 등. 내구성 좋고 유지관리 쉬움. 모던하고 산업적인 느낌.)
- `acoustic_panel` — Sound-absorbing panels (PET, mineral wool, etc.) (흡음 패널. 패브릭, 펠트, 우드울, 타공보드 등 다양한 재질. 잔향을 줄이고 소음 개선 목적.)
- `stretch_ceiling` — PVC or fabric stretch ceiling (텐션 천장 / 막천장. 얇은 PVC나 패브릭을 당겨서 설치. 이음매 없이 매끈한 표면.)
- `concrete` — Exposed slab or concrete finish (노출 콘크리트 천장. 구조체를 그대로 노출. 거칠고 인더스트리얼한 분위기.)

---

## 2. ceiling_form (NOT NULL)

**Description:**

Structural or architectural ceiling profile.

This is one of the most important fields for concept matching.

**Allowed Values (recommended):**

```
flat
tray
coffered
vaulted
beamed
suspended
slatted
panelled
exposed_structure
```

### Meaning

- `flat` — Standard flat ceiling (평천장. 가장 기본적인 형태. 단차 없이 평평한 천장. 깔끔하고 미니멀한 느낌.)
- `tray` — Recessed center ceiling (트레이 천장. 중앙이 한 단 위로 올라간 형태. 간접조명 넣기 좋음. 공간이 더 높아 보이는 효과.)
- `coffered` — Grid box pattern ceiling (코퍼드 천장. 격자 형태로 들어간 천장. 클래식하고 고급스러운 느낌.)
- `vaulted` — Arched or vaulted ceiling (볼트 천장. 아치형 또는 경사진 높은 천장. 공간이 매우 웅장해 보임.)
- `beamed` — Exposed or decorative beams (보 노출 천장. 구조 보를 디자인 요소로 노출. 러스틱하거나 인더스트리얼한 분위기.)
- `suspended` — Drop or secondary ceiling (서스펜디드 천장. 구조 천장 아래에 매달아 설치한 천장. 설비 숨기기 좋고 유지관리 편함.)
- `slatted` — Linear slat system (슬랫 천장. 얇은 선형 루버가 반복되는 형태. 개방감 있으면서도 리듬감 있는 디자인.)
- `panelled` — Structured panel divisions (패널 천장. 일정한 모듈 패널이 반복되는 형태. 규칙적이고 정돈된 인상.)
- `exposed_structure` — Exposed structure / ducts (구조 노출 천장. 슬래브, 배관, 덕트, 트러스 등을 그대로 노출. 산업적이고 자유로운 분위기.)

---

## 3. tone (NOT NULL)

**Description:**

Mood-level color direction (NOT the actual color).

Represents brightness + warmth/coolness.

**Allowed Values (recommended):**

```
light_warm
warm_neutral
neutral
cool_neutral
light_cool
dark_warm
dark_cool
```

### Meaning

- `light_warm` — Bright and warm
- `warm_neutral` — Warm neutral (off-white, beige)
- `neutral` — Balanced neutral
- `cool_neutral` — Cool gray/white balance
- `light_cool` — Bright and cool
- `dark_warm` — Dark and warm
- `dark_cool` — Dark and cool

---

## 4. color_family (Optional)

**Description:**

Color group (not specific color codes).

**Allowed Values (recommended):**

```
white
off_white
beige
taupe
gray
blue_gray
natural_wood
walnut
black
metallic
```

### Explanation

- `tone` = emotional direction
- `color_family` = visual color category

---

## 5. lighting_strategy (text[])

**Description:**

Lighting integration methods compatible with this ceiling.

Multiple values allowed.

**Allowed Values (recommended):**

```
recessed
cove
linear_cove
slot_recessed
pendant
chandelier
track
surface_mounted
integrated_led
backlit
wall_wash
```

### Meaning

- `recessed` — Downlight (매입 다운라이트. 천장 안으로 들어가 보이지 않게 설치. 빛이 아래로 직접 떨어짐.)
- `cove` — Indirect cove lighting (간접 코브 조명. 천장 단차 안쪽에 숨겨 빛을 반사시킴. 눈부심이 적고 부드러운 분위기.)
- `linear_cove` — Linear strip inside cove (코브 내부 라인 조명. 코브 안에 LED 라인 조명 삽입. 균일하고 현대적인 느낌.)
- `slot_recessed` — Linear recessed slot (슬롯 매입 조명. 천장에 얇은 선 형태로 매입. 건축적인 느낌 강조.)
- `pendant` — Pendant light (펜던트 조명. 천장에서 내려오는 조명. 포인트 조명으로 많이 사용.)
- `chandelier` — Decorative chandelier (샹들리에. 장식적이고 화려한 조명. 클래식하거나 럭셔리한 분위기.)
- `track` — Track lighting (트랙 조명. 레일 위에 조명을 여러 개 설치. 각도 조절 가능.)
- `surface_mounted` — Surface mounted fixture (직부등. 천장에 붙이는 형태. 매입이 어려운 구조에서 사용.)
- `integrated_led` — LED panel / integrated light (일체형 LED 패널. 패널 형태로 천장에 삽입. 균일하고 밝은 빛.)
- `backlit` — Backlit diffused surface (백라이트 조명. 반투명 패널 뒤에서 빛을 쏘는 방식. 천장이 빛나는 효과.)
- `wall_wash` — Wall wash lighting (월워시 조명. 벽을 균일하게 밝히는 조명. 공간이 넓어 보이는 효과.)

**Example Storage:**

```sql
ARRAY['recessed','cove','linear_cove']
```

---

## 6. room_type (text[])

**Description:**

Target room types where this ceiling product is most suitable.

Multiple values allowed.

**Allowed Values (recommended):**

```
living_room
bedroom
kitchen
dining_room
bathroom
hallway
office
studio
entryway
open_plan
```

### Meaning

- `living_room` — Living room / family room (거실. 가족이 모이는 주요 공간. 넓고 개방적인 천장이 어울림.)
- `bedroom` — Bedroom (침실. 편안하고 차분한 분위기. 간접조명과 부드러운 톤이 적합.)
- `kitchen` — Kitchen (주방. 습기에 강한 소재 필요. 밝고 기능적인 조명이 중요.)
- `dining_room` — Dining room (다이닝룸. 식탁 위 펜던트 조명과 잘 어울리는 천장. 분위기 연출 중요.)
- `bathroom` — Bathroom (욕실. 방습 성능 필수. 매끈하고 관리 쉬운 소재 선호.)
- `hallway` — Hallway / corridor (복도. 좁은 공간에서 높이감을 살려주는 디자인.)
- `office` — Home office / workspace (서재 / 홈오피스. 집중력에 좋은 조명과 흡음 성능 고려.)
- `studio` — Studio / multipurpose room (스튜디오 / 다목적실. 유연한 조명 배치가 가능한 천장.)
- `entryway` — Entryway / foyer (현관. 첫인상을 결정하는 공간. 포인트 조명이나 높은 천장 효과.)
- `open_plan` — Open-plan living (오픈 플랜. 거실+주방+다이닝이 하나로 연결된 공간. 천장으로 영역을 구분할 수 있음.)

**Example Storage:**

```sql
ARRAY['living_room','dining_room','open_plan']
```

---

## 7. why_it_works (NOT NULL)

**Description:**

Explains why this ceiling choice fits the concept.

Free text.

Example:

```
Bright off-white plaster enhances natural light diffusion and maintains an airy atmosphere.
```

---

## 8. styling_tip (Optional)

**Description:**

Styling guidance for furniture, paint, molding, or lighting placement.

Free text.

---

## 9. pro_move (Optional)

**Description:**

Expert-level recommendation or design detail.

Free text.

---

## 10. image_url (Optional)

**Description:**

Direct URL to the product image (main product photo).

Should be a clean URL without query parameters when possible.

---

## 11. lifestyle_image_url (Optional)

**Description:**

Reference image showing the product installed in a real room setting.

---

# Example Insert (Fresh Air Glow Style)

```sql
INSERT INTO public.t_shopping_product_concept_ceiling_meta
(product_concept_id, material_type, ceiling_form, tone, color_family, lighting_strategy, room_type, why_it_works, image_url)
VALUES
(123, 'plaster', 'flat', 'light_warm', 'off_white',
 ARRAY['recessed','cove'],
 ARRAY['living_room','dining_room','open_plan'],
 'Bright off-white plaster diffuses natural light while recessed and cove lighting maintain a soft airy glow.',
 'https://example.com/product-image.jpg');
```

---

# Design Philosophy Summary

Ceiling design hierarchy:

1. **Structure (ceiling_form)** — most important
2. **Lighting strategy** — second most important
3. **Tone** — mood control
4. **Material** — supportive
5. **Color family** — optional enhancement

---

# Search Criteria Hints

When searching for ceiling products matching a concept, translate these fields into search terms:

| Field | Search Strategy |
|---|---|
| `material_type` | Use as material filter (e.g., "plaster ceiling", "acoustic ceiling panel") |
| `ceiling_form` | Use as structural keyword (e.g., "tray ceiling", "suspended ceiling tile") |
| `tone` | Map to color keywords: light_warm → "warm white", light_cool → "bright white", etc. |
| `color_family` | Use directly as color filter (e.g., "white", "off-white", "natural wood") |
| `lighting_strategy` | Search for compatible fixtures (e.g., "recessed downlight", "LED cove strip", "pendant lamp") |

### Store-Specific Search Tips

| Store | Search Pattern |
|---|---|
| IKEA | `site:ikea.com/us/en {ceiling_form} {material} {color}` |
| Zara Home | `site:zara.com/us/en {product_type} {material}` (limited ceiling products) |
| Home Depot | `site:homedepot.com {material_type} ceiling {color}` |
| Specialty | Search manufacturer sites directly for specification-grade products |
