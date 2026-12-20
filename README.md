# nn-lab

A hands-on lab for building a small neural network from scratch in
TypeScript, with no ML libraries, and drawing it in the browser so you can
see what the numbers look like.

## Status (December 2026)

Early stage. A network can be **created and drawn**; it can't compute
outputs or learn yet.

| Date | Step |
|---|---|
| 2026-09-11 | Project scaffold: React + TypeScript + Vite, in `ts/` |
| 2026-09-12 | First drawing of the network: a line per connection, a circle per node |
| 2026-09-12 | "New Network" button to generate a fresh random network |

## Running it

```sh
cd ts
npm install      # first time only
npm run dev      # opens at http://localhost:5173
npm run build    # type-check + production build
```

The browser shows an 800 × 400 canvas and a **New Network** button. The
developer console logs the expected vs. actual parameter count and a table of
the network.

## How it works

### The network (`ts/src/network/network.ts`)

A network is described by its layer sizes, e.g. `[3, 4, 1]` = 3 inputs, one
hidden layer of 4 nodes, 1 output.

```ts
type NeuralNet = {
  layers: number[]         // nodes per layer
  weights: number[]        // every connection weight, in one flat array
  biases: number[]         // every node bias (layers after the input), flat
  weightOffsets: number[]  // where each layer's weights start in `weights`
  biasOffsets: number[]    // where each layer's biases start in `biases`
}
```

- **`createNetwork(layers)`** fills weights and biases with random values
  from −1 to 1.
- Weights are stored per layer, then per destination node, then per source
  node, so the weight from node `k` in layer `L−1` to node `j` in layer `L` is
  at `weightOffsets[L] + j × layers[L−1] + k`.
- **`getWeight(net, layer, node, fromNode)`** / **`getBias(net, layer, node)`**
  read single values (with matching `getWeightIndex` / `getBiasIndex`). Layer
  numbers are 0-based; layer 0 is the input layer and has no biases.
- **`countParameters(layers)`** = Σ (inputs × outputs) weights + Σ outputs
  biases, used as a sanity check. `[3, 4, 1]` → 12 + 4 weights, 4 + 1 biases =
  21.

### The picture (`ts/src/App.tsx`)

Each layer is a column, nodes evenly spaced within it.

- **Lines** = weights: **blue** positive, **red** negative; thickness =
  `|weight| × 4 + 1`.
- **Circles** = nodes: input nodes are small **black** dots; other nodes are
  sized by bias, `|bias| × 15 + 5`, **blue** positive, **red** negative.

### Placeholders

- `ts/src/network/train.ts` — a comment only; training goes here.
- `ts/src/network/data.ts` — empty; training data goes here.

## Notes on the current code

- **The "seed" isn't a seed yet.** The button bumps a `seed` counter, which
  just re-renders the page; the network uses `Math.random()`, so the same
  network can't be recreated. A real seeded random generator would make
  "network #5" the same every time.
- **A new network is created on every render**, not only when the button is
  pressed (it's built in the component body). Wrapping it in
  `useMemo(() => createNetwork(layers), [seed])` would tie it to the button.
- `ts/README.md` is still the Vite template's text.

## Possible next steps

1. Seeded random numbers, so a network can be recreated from its seed.
2. **Forward pass**: feed inputs through the layers (weighted sum + bias, then
   an activation such as sigmoid or tanh) and show the output.
3. Show activations on the drawing (e.g. shade nodes by their value).
4. A small dataset in `data.ts` (e.g. XOR or a simple 2-D classification).
5. **Training** in `train.ts`: a loss function, then backpropagation and
   gradient descent; redraw as the weights change.
6. Controls for layer sizes and learning rate.
