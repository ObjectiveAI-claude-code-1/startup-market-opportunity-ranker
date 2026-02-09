# Startup Market Opportunity Ranker

A vector function that compares multiple startup ideas head-to-head on market potential, producing a relative ranking.

## Input Schema

The input is an object with an `items` field containing an array of startup ideas to compare:

```json
{
  "items": [
    "An AI-powered personal stylist",
    { "type": "image", "url": "https://example.com/slide.jpg" },
    ["A decentralized tutor marketplace", { "type": "video", "url": "https://example.com/demo.mp4" }]
  ]
}
```

Each item can be a string, multimodal part (image/audio/video), or composite array.

## Output

A vector of scores (one per item) summing to ~1, reflecting relative market attractiveness. Higher scores indicate stronger market opportunity relative to other ideas.

## Evaluation Criteria

1. **TAM Comparison**: Which ideas target the largest ultimate markets?
2. **SAM Reality**: What portion can each approach realistically capture?
3. **Market Growth**: Is the market expanding, stable, or contracting?
4. **Market Timing**: Is the market ready for this solution now?
5. **Customer Pain Intensity**: How badly do customers need this?
6. **Willingness to Pay**: Can customers afford it and will they prioritize it?