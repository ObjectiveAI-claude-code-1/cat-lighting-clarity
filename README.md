# cat-lighting-clarity

A scalar function that answers one question: **can you see the cat?**

`cat-lighting-clarity` evaluates how effectively the lighting in a photograph reveals a cat as a visible, legible subject. It returns a score between 0 and 1 — where 0 means the lighting has completely failed to show the cat, and 1 means the lighting does its job flawlessly. The function is deliberately indifferent to artistic merit, mood, drama, or the source of the light. A flat fluorescent kitchen light that fully illuminates a tabby scores just as well as golden-hour sunlight on a Persian, so long as both make the cat visible.

---

## Input

The function accepts a single input:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `image` | `image` | Yes | A photograph containing a cat. |

No metadata, camera settings, or context about the lighting source is required. The photograph itself contains everything the function needs — mirroring the experience of a viewer, who starts and ends with the image alone.

---

## Output

A **scalar value between 0 and 1**, representing the overall effectiveness of the lighting at revealing the cat.

| Score Range | Interpretation |
|-------------|----------------|
| **0.8 – 1.0** | Excellent lighting clarity. The cat is fully visible — features are legible, brightness is well-balanced, and colors appear natural. |
| **0.5 – 0.8** | Adequate lighting clarity. The cat is mostly visible, but some areas may suffer from partial overexposure, shadow, or mild color distortion. |
| **0.2 – 0.5** | Poor lighting clarity. Significant portions of the cat are obscured by lighting problems — lost in brightness, buried in shadow, or distorted by color casts. |
| **0.0 – 0.2** | Very poor lighting clarity. The lighting has largely failed to show the cat. Features are illegible, exposure is severely imbalanced, or colors are heavily distorted. |

The final score is the mean of three independent task scores, each evaluating one quality of lighting clarity.

---

## What It Evaluates

The function evaluates lighting effectiveness along **three independent qualities**. These are functional dimensions — not aesthetic ones. Each addresses a specific way that light can succeed or fail at the task of revealing a cat.

### 1. Feature Legibility

*Can the viewer perceive the cat's physical details?*

This task examines whether the lighting reveals the cat's defining features: the texture of its fur, the structure of its face (ears, whiskers, muzzle, eyes), and the contour of its body. High feature legibility means a viewer can see these details naturally and immediately, without squinting or guessing. Low feature legibility means the cat's features have been erased — swallowed by shadow, blown out by overexposure, or flattened into an indistinct mass that blends with its surroundings.

Feature legibility is not about resolution or focus. A slightly soft photograph with good lighting can score well. A tack-sharp photograph where the cat is silhouetted into a featureless void will score poorly.

### 2. Luminance Balance

*Does the brightness stay within a range that preserves detail?*

This task evaluates whether the light maintains a functional brightness range across the cat's body. It checks for two destructive extremes: **overexposure** (blown-out regions where fur becomes featureless white and hot spots pull attention away from the cat) and **underexposure** (deep shadow where edges dissolve and the cat becomes indistinguishable from its background).

Luminance balance does not demand perfectly even illumination. Natural gradations of light and shadow are acceptable and can enhance the perception of three-dimensional form. What it demands is that no region of the cat is pushed so far into brightness or darkness that the detail there is irrecoverable. The score penalizes these extremes in proportion to their severity and extent.

### 3. Chromatic Fidelity

*Do the cat's colors look natural and undistorted?*

This task determines whether the lighting preserves a coherent, natural rendering of the cat's coloring. It checks for unnatural color casts introduced by the light source — sickly greens from fluorescents, aggressive oranges from uncorrected tungsten, cold blues from deep shade — that shift the cat's appearance away from what a viewer would expect.

Chromatic fidelity does not require scientific color accuracy. Slight warmth or coolness is natural and acceptable. What it penalizes is distortion strong enough to interfere with clarity: a white cat that appears yellow, a ginger cat that reads as muddy brown, a black cat that takes on a synthetic purple tint. When color casts dominate, the cat looks wrong — and wrongness undermines clarity.

---

## Use-Cases

### Quality Filtering and Curation
For any system that collects, curates, or presents photographs of cats, `cat-lighting-clarity` serves as a first-pass quality gate. It can flag or exclude images where the cat is not adequately visible before they are published, shared, or featured.

### Photographic Diagnostics
Photographers reviewing a batch of cat photographs can use the function to quickly identify which shots suffered from lighting problems — which ones lost the cat to overexposure, which buried it in shadow, and which introduced color casts that distorted its appearance.

### Dataset Cleaning for Machine Learning
Models trained on images of cats perform better when the cats are actually visible in the training data. `cat-lighting-clarity` can filter datasets to ensure images meet a minimum standard of visual clarity, removing noise caused by poor lighting.

---

## Design Philosophy

This function is built on a single conviction: **showing the cat is the first duty of a photograph of a cat.** Before any judgment of beauty, mood, or artistic merit can be made, the cat must be visible. Its fur must have texture. Its face must have shape. Its eyes must have depth. Its body must have contour.

`cat-lighting-clarity` does not aspire to be a comprehensive photography critic. It aspires only to answer whether the light has done its most basic job. It evaluates visibility — feature legibility, luminance balance, and chromatic fidelity — because these are the preconditions for recognition itself. Before anything else, the viewer must be able to see the cat.