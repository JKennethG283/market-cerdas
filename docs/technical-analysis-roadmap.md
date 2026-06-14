# Technical Analysis Roadmap

This roadmap documents the boundary between support/resistance Auto Analysis, the first conservative classic-pattern scanner, and later pattern families.

## Implemented Boundary

Auto Analysis remains support/resistance first. The engine stays focused on visible-range swing highs, swing lows, clustered price zones, recency, distance from current price, volume context, breakout or bounce context, and volatility context.

Classic pattern scanning is a consumer of that same context. It does not start from raw candles alone, and it should not change support/resistance level detection rules just to make a pattern appear.

The current pattern scanner can label conservative versions of:

- Double bottoms.
- Double tops.
- Cup and handle.
- Triangles, including ascending, descending, and symmetrical variants.
- Ascending and descending support/resistance trendlines.

## Later Candidate Patterns

Later phases may add conservative detection for:

- Head-and-shoulders and inverse head-and-shoulders.
- Wedges, including rising and falling variants.
- Flags and pennants after strong directional moves.

These patterns carry a high risk of over-detection. Many ordinary consolidations can be forced into a familiar name after the fact, especially when the visible range is short, noisy, or missing volume confirmation. Detection should prefer no pattern over a weak label.

## Reuse Existing Context

Pattern detection should reuse:

- Support/resistance levels and zones as neckline, ceiling, floor, breakout, and invalidation context.
- Swing points from the pivot detector as the only allowed anchors for pattern geometry.
- Volume context to distinguish confirmed moves from weak participation.
- Volatility context, including ATR-style range checks, to avoid treating normal noise as a meaningful break.

The scanner may add geometry and sequence rules, but it should not change the level detection rules just to make a classic pattern appear.

## Confidence Language

Pattern outputs must use strict confidence thresholds. A pattern label should only appear when the required swing sequence, level alignment, timing, volume context, and volatility context all clear documented minimums.

Until those minimums are met, the UI and AI handoff should either omit the pattern or use "possible pattern" language. Examples:

- "Possible double top forming near the visible resistance zone."
- "Possible triangle consolidation; confirmation would require a clear break from the current range."

Avoid fake probability precision. Do not show exact probabilities such as "73% chance of breakout" unless those probabilities come from backtesting or statistical validation on comparable historical data. Exact probabilities require backtesting or statistical validation before being shown.

Qualitative confidence labels such as low, medium, and high are acceptable when they are tied to visible evidence and documented thresholds. They should describe evidence quality, not expected profit or a recommendation.

## AI Explanation Guardrails

AI explanations should remain educational and not financial advice. Pattern explanations should:

- Explain what visible evidence supports or weakens a possible pattern.
- Present bullish, neutral, and bearish scenarios where useful.
- Avoid direct buy, sell, stop-loss, take-profit, position sizing, or timing instructions.
- State when a pattern is unconfirmed or when volume and volatility context weaken the read.
- Prefer plain language over trader jargon when explaining uncertainty.

The goal is to help users understand the chart structure, not to tell them what trade to place.
