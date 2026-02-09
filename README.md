# Startup Market Opportunity Ranker

A vector function that compares multiple startup ideas head-to-head on market potential, producing a relative ranking.

## Overview

This function evaluates startup ideas across six key dimensions of market opportunity, then synthesizes them into a holistic assessment. It produces a vector of scores (one per item) summing to approximately 1, where higher scores indicate stronger relative market opportunity.

## Input Format

The input is an object with an `items` field containing an array of startup ideas to compare:

```json
{
  "items": [
    "An AI-powered personal stylist",
    { "type": "image_url", "image_url": { "url": "https://example.com/slide.jpg" } },
    ["A decentralized tutor marketplace", { "type": "video_url", "video_url": { "url": "https://example.com/demo.mp4" } }]
  ]
}
```

Each item can be:
- **String**: A text description of the startup idea
- **Image**: An image representing the idea (pitch deck slide, mockup)
- **Video**: A video presenting the idea (demo, pitch)
- **Composite array**: Combining multiple content types

## Output Format

Returns a vector of scores, one per input item, summing to approximately 1:

```json
[0.45, 0.35, 0.20]
```

Higher scores indicate stronger relative market opportunity compared to other ideas in the same evaluation.

## Evaluation Criteria

The function evaluates each startup idea across six dimensions:

### 1. Total Addressable Market (TAM)
- Ubiquity of the problem
- Frequency of need
- Transaction value
- Global applicability
- Adjacent market potential

### 2. Serviceable Addressable Market (SAM)
- Geographic constraints
- Regulatory barriers
- Language and cultural barriers
- Technical constraints
- Go-to-market feasibility

### 3. Market Growth Trajectory
- Current growth rate
- Growth sustainability
- Growth drivers
- Market lifecycle position
- Disruption risk

### 4. Market Timing
- Technology readiness
- Behavioral readiness
- Regulatory clarity
- Economic conditions
- Competitive landscape

### 5. Customer Pain Intensity
- Frequency of pain
- Severity of impact
- Customer awareness
- Existing solution adequacy
- Consequences of inaction

### 6. Willingness to Pay
- Economic capacity
- Budget existence
- Value capture potential
- Price sensitivity
- Purchasing authority

### 7. Holistic Synthesis
Integrates all dimensions, considering strengths compensating for weaknesses, deal-breakers, and overall investment attractiveness.

## Use Cases

- **Investors**: Screen deal flow and compare opportunities
- **Founders**: Choose between startup ideas or product directions
- **Corporate Innovation**: Evaluate internal proposals
- **Accelerators**: Rank startup applications for admission

## Example

```json
{
  "items": [
    "A B2B SaaS platform for restaurant inventory management with AI-powered demand forecasting",
    "A social network for sharing dreams you had last night",
    "An AI agent that autonomously manages your email inbox"
  ]
}
```

Might produce scores like `[0.42, 0.15, 0.43]`, indicating the restaurant SaaS and email AI have stronger market opportunities than the dream-sharing social network.
