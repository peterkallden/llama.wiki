# ASTC Vulkan representations and algorithms

Every ASTC payload is a standard 128-bit block. The experiment changes offline
source construction and shader-side interpretation, not Vulkan's ASTC decoder.

## D1: one weight per texel

D1 maps one logical scalar weight to one sampled texel. The encoder normalizes
a tensor/block, makes a source image, asks the offline encoder for legal ASTC
candidates, exact-decodes them, and ranks them by activation-aware error rather
than image quality.

The scalar form is the mandatory fallback candidate. A scalar-anchored
luminance/alpha gauge form can encode a base q plus a zero-sum structured
field G:

~~~text
L = q + G
A = q - G
~~~

The semantic decoder reconstructs the intended scalar from those channels.
The gauge may put error in directions that are less harmful for a matrix-vector
product, but it is retained only when held-out evidence beats the scalar
control.

## D2: two logical weights per texel

D2 pairs rows so the RGBA texel carries two logical values. Its physical image
has half the logical height, and each physical block needs a small layout map
to say whether its paired semantics are RG/B or R/GB. The map costs one bit per
physical block, not a large per-weight table.

D2 is not free doubled density: pairing introduces shared endpoint,
interpolation and layout decisions. It needs its own source builder, semantic
decoder, deterministic edge padding, CPU oracle and Vulkan shader. The D2-LA
variant uses a luminance/alpha pair with a versioned semantic decoder rather
than pretending that ASTC exposes two independent planes. It remains
experimental.

## E1: token-local embedding lookup

E1 differs from D1/D2. Matrix paths consume activations in matvecs; embeddings
are token-indexed get_rows lookups. E1 therefore uses a token-local ASTC
representation so a requested token can be fetched without depending on
adjacent token rows or a matrix execution path.

The 10x5 footprint trades storage density against a bounded direct-lookup
layout. The compiled container carries E1 payload and affine-table annexes as
immutable sections. Native embedding storage remains the fallback until E1
also has a complete model-quality and strict-resource gate.

## Offline candidate selection

The optimizer never encodes during inference. It builds a bounded legal
candidate bank per physical block, evaluates decoded candidates in activation
space, retains scalar/native controls, and uses calibration, validation-prefix
stopping and untouched holdout data. A later global composition pass can reject
individually reasonable tensors whose combined error harms the model.

## Nominal storage rates

| Representation / footprint | Nominal physical rate |
| --- | ---: |
| D1 4x4 | 8.00 bits per weight |
| D1 6x6 | 3.56 bits per weight |
| D1 10x8 | 1.60 bits per weight |
| D2 6x5 | 2.13 bits per logical weight, plus layout map |
| D2 8x5 | 1.60 bits per logical weight, plus layout map |
| D2 10x5 | 1.28 bits per logical weight, plus layout map |

These describe payload density before padding and metadata. They are not
independent exact information bits per weight and are not quality results.
