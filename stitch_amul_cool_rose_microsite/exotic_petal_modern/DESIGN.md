---
name: Exotic Petal Modern
colors:
  surface: '#fff7fa'
  surface-dim: '#e2d7dd'
  surface-bright: '#fff7fa'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#fcf1f7'
  surface-container: '#f6ebf1'
  surface-container-high: '#f0e5eb'
  surface-container-highest: '#eae0e6'
  on-surface: '#1f1a1e'
  on-surface-variant: '#544249'
  inverse-surface: '#342f33'
  inverse-on-surface: '#f9eef4'
  outline: '#87717a'
  outline-variant: '#dac0c9'
  surface-tint: '#a43073'
  primary: '#a43073'
  on-primary: '#ffffff'
  primary-container: '#f472b6'
  on-primary-container: '#6d0047'
  inverse-primary: '#ffafd3'
  secondary: '#745b01'
  on-secondary: '#ffffff'
  secondary-container: '#ffdc7d'
  on-secondary-container: '#796006'
  tertiary: '#815436'
  on-tertiary: '#ffffff'
  tertiary-container: '#c99370'
  on-tertiary-container: '#522d12'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffd8e7'
  primary-fixed-dim: '#ffafd3'
  on-primary-fixed: '#3d0026'
  on-primary-fixed-variant: '#85145a'
  secondary-fixed: '#ffe08c'
  secondary-fixed-dim: '#e4c366'
  on-secondary-fixed: '#241a00'
  on-secondary-fixed-variant: '#584400'
  tertiary-fixed: '#ffdcc7'
  tertiary-fixed-dim: '#f5ba95'
  on-tertiary-fixed: '#311300'
  on-tertiary-fixed-variant: '#663d21'
  background: '#fff7fa'
  on-background: '#1f1a1e'
  surface-variant: '#eae0e6'
typography:
  headline-lg:
    fontFamily: Hanken Grotesk
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.02em
  headline-lg-mobile:
    fontFamily: Hanken Grotesk
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
    letterSpacing: -0.01em
  headline-md:
    fontFamily: Hanken Grotesk
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  body-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-md:
    fontFamily: Hanken Grotesk
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 20px
    letterSpacing: 0.05em
  label-sm:
    fontFamily: Hanken Grotesk
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  base: 8px
  container-max: 1280px
  gutter: 24px
  margin-mobile: 16px
  margin-desktop: 64px
  section-gap: 80px
---

## Brand & Style

The brand personality is **refreshing, indulgent, and sophisticated**. It targets a contemporary audience looking for a premium beverage experience that balances traditional flavors with a modern aesthetic. 

The design style is **Corporate Modern with a Soft Minimalist twist**. It prioritizes high-quality product photography and generous white space to evoke a sense of "cool" and cleanliness. By blending the organic softness of the rose petal with the structured precision of a modern SaaS interface, the UI feels both appetizing and technologically refined. Subtle glassmorphic touches are used sparingly to mimic the condensation on a chilled bottle, enhancing the sensory appeal.

## Colors

The palette is derived directly from the Amul Kool Exotic Rose visual identity:

*   **Primary (Rose Pink):** A vibrant yet soft pink used for primary actions and brand accents.
*   **Secondary (Exotic Gold):** A sophisticated golden-brown used for premium callouts, borders, and decorative elements.
*   **Tertiary (Deep Cocoa):** Taken from the bottle cap, this is used for high-contrast typography and deep structural elements.
*   **Neutral (Petal White):** A warm, slightly pink-tinted white that serves as the primary background color to maintain a soft, inviting atmosphere.

Success, warning, and error states should utilize desaturated versions of green and red to remain harmonious with the warm, floral palette.

## Typography

This design system utilizes a duo of contemporary sans-serifs. **Hanken Grotesk** provides a sharp, professional edge for headlines and navigation, while **Plus Jakarta Sans** offers softer, more approachable curves for body copy and descriptions, echoing the "rounded" nature of the product.

Hierarchy is established through significant scale differences. Headlines should be tightly tracked and bold to command attention, while body text remains airy and legible. For mobile, headline sizes are aggressively scaled down to ensure the "clean" aesthetic isn't compromised by awkward text wrapping.

## Layout & Spacing

The layout follows a **fluid grid model** with generous padding to emphasize a "premium" feel. 

*   **Desktop:** A 12-column grid with wide 64px outer margins. Content is often centered with significant whitespace (Section Gaps) to prevent the UI from feeling cluttered.
*   **Tablet:** An 8-column grid with 32px margins. 
*   **Mobile:** A 4-column grid with 16px margins. 

The spacing rhythm is based on a **8px baseline**. Padding inside cards and containers should favor "breathability" over density; when in doubt, increase the white space to maintain the refreshing brand promise.

## Elevation & Depth

Visual hierarchy is achieved through **Tonal Layers** and **Ambient Shadows**. 

*   **Surface Hierarchy:** Backgrounds use the Neutral (Petal White). Cards and containers use pure White (#FFFFFF) to subtly lift from the page.
*   **Shadows:** Use extremely soft, diffused shadows with a slight Pink/Rose tint (`rgba(244, 114, 182, 0.08)`) rather than pure grey. This makes the UI feel "lit" by a warm, appetizing light source.
*   **Glassmorphism:** Use for floating navigation bars or over-image overlays. A background blur of `12px` combined with a `1px` stroke in semi-transparent White creates a chilled, glass-like effect.

## Shapes

The shape language is **Rounded**, reflecting the smooth contour of the Amul Kool bottle. 

*   **Standard Components:** (Buttons, Inputs) Use a 0.5rem (8px) radius.
*   **Cards:** Use `rounded-lg` (1rem / 16px) to create a soft, friendly framing for imagery.
*   **Promotional Banners:** Can use `rounded-xl` (1.5rem / 24px) for a more distinct, pill-like appearance that feels modern and playful.

## Components

### Buttons
Primary buttons use the Rose Pink background with White text. Secondary buttons use a Golden-Brown outline with matching text. All buttons feature a subtle 2px transition on hover, deepening the shadow slightly.

### Input Fields
Inputs are minimal: a 1px border in a desaturated Rose-Grey, becoming Rose Pink on focus. Labels are always set in Hanken Grotesk (Label-MD) for a technical, clean look.

### Cards
Product cards should have no visible borders; instead, they rely on the white-on-neutral lift and the tinted ambient shadows. They must include generous internal padding (min 24px).

### Chips
Used for flavor tags (e.g., "Exotic," "Chilled"). Use a light Rose tint background with Primary Pink text. Radii should be "Pill-shaped" regardless of the system default for a more organic feel.

### Lists
List items are separated by thin, low-opacity Golden-Brown dividers (`#A88B34` at 10% opacity) to maintain a premium, structured feel without breaking the visual flow.