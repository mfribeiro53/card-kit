# Card Kit

A configuration-driven Bootstrap card enhancement library providing:

- **Metric/Stat Cards** - Dynamic value display with thresholds and color coding
- **Card Actions** - Collapse, refresh, close, fullscreen
- **State Management** - Persist card states via localStorage
- **Loading States** - Built-in loading overlays
- **Toast Notifications** - Integrated feedback system
- **Event System** - Custom events for card lifecycle

## Installation

```bash
npm install github:mfribeiro53/card-kit
```

## Quick Start

```javascript
import { initializeCards, updateMetricCard, showToast } from '@mfribeiro/card-kit';

// Initialize all cards on the page
initializeCards();

// Update a metric card with threshold-based styling
updateMetricCard('alertCard', {
  value: 42,
  label: 'Active Alerts',
  icon: 'exclamation-triangle',
  description: 'Last 24 hours',
  thresholds: { warning: 10, danger: 50 }
});

// Show a toast notification
showToast('Card updated successfully', 'success');
```

## Card Types

### Stat Card
Display a single metric with optional change indicator:

```javascript
import { updateStatCard } from '@mfribeiro/card-kit';

updateStatCard('salesCard', {
  value: '$12,345',
  label: 'Total Sales',
  change: 12.5  // percentage change
});
```

### Metric Card (with thresholds)
Cards that change color based on value thresholds:

```javascript
import { updateMetricCard } from '@mfribeiro/card-kit';

updateMetricCard('errorCard', {
  value: 5,
  label: 'Errors',
  icon: 'bug',
  thresholds: {
    warning: 3,   // Yellow when >= 3
    danger: 10    // Red when >= 10
  }
});
```

## Card Actions

Cards support built-in actions via `data-card-action` attributes:

```html
<div class="card" data-card-type="stat" id="myCard">
  <div class="card-header">
    <span class="card-title">My Card</span>
    <div class="card-actions">
      <button data-card-action="refresh"><i class="bi bi-arrow-clockwise"></i></button>
      <button data-card-action="collapse"><i class="bi bi-chevron-up"></i></button>
      <button data-card-action="fullscreen"><i class="bi bi-arrows-fullscreen"></i></button>
      <button data-card-action="close"><i class="bi bi-x"></i></button>
    </div>
  </div>
  <div class="card-body-wrapper">
    <div class="card-body">
      <!-- Content -->
    </div>
  </div>
</div>
```

## Custom Refresh Handlers

Register custom refresh logic for specific cards:

```javascript
import { registerCardHandler } from '@mfribeiro/card-kit';

registerCardHandler('myCard', {
  refresh: async (card) => {
    const data = await fetch('/api/my-data').then(r => r.json());
    // Update card content
    return data;
  }
});
```

## Events

Cards emit custom events you can listen to:

```javascript
document.getElementById('myCard').addEventListener('card:refresh', (e) => {
  console.log('Card refreshed:', e.detail.cardId);
});

// Available events:
// - card:initialized
// - card:action
// - card:collapse
// - card:refresh
// - card:closed
// - card:fullscreen
// - card:updated
// - card:stat-updated
```

## Configuration Loading

Load card configurations from JSON:

```javascript
import { loadCardConfig } from '@mfribeiro/card-kit';

const config = await loadCardConfig('/config/cards/my-card.json');
```

## API Reference

### Core Functions

| Function | Description |
|----------|-------------|
| `initializeCards()` | Initialize all cards on the page |
| `initializeCard(element)` | Initialize a single card |
| `getCard(cardId)` | Get card instance with helper methods |
| `updateCardContent(cardId, content)` | Update card body content |
| `updateStatCard(cardId, stats)` | Update stat card values |
| `updateMetricCard(cardId, config)` | Update metric card with thresholds |

### State Management

| Function | Description |
|----------|-------------|
| `showLoading(card)` | Show loading overlay |
| `hideLoading(card)` | Hide loading overlay |
| `saveCardState(cardId, state)` | Save state to localStorage |
| `restoreCardState(cardId)` | Restore state from localStorage |

### Utilities

| Function | Description |
|----------|-------------|
| `showToast(message, type)` | Show toast notification |
| `escapeHTML(text)` | Escape HTML entities |
| `sanitizeHTML(html)` | Sanitize HTML string |
| `registerCardHandler(cardId, handlers)` | Register custom handlers |

## License

MIT
