<template>
  <div class="item">
    <i>
      <slot name="icon"></slot>
    </i>
    <div class="details">
      <h3>
        <slot name="heading"></slot>
      </h3>
      <slot></slot>
    </div>
  </div>
</template>

<style scoped>
.welcome-item {
	display: flex;
	gap: 20px;
	padding: 24px;
	border: 1px solid var(--color-border);
	border-radius: 12px;
	background: var(--color-background-soft);
	transition: border-color 0.2s ease, background-color 0.2s ease;
}

.welcome-item:hover {
	border-color: var(--color-border-hover);
	background: var(--color-background-mute);
}

.icon-container {
	flex-shrink: 0;
	width: 48px;
	height: 48px;
	display: flex;
	align-items: center;
	justify-content: center;
}

.icon-container svg {
	width: 32px;
	height: 32px;
	fill: currentColor;
	color: var(--color-text);
	opacity: 0.85;
	transition: opacity 0.2s ease;
}

.welcome-item:hover .icon-container svg {
	opacity: 1;
}

.content {
	flex: 1;
}

.heading {
	color: var(--color-heading);
	font-size: 20px;
	font-weight: 600;
	margin: 0 0 12px;
}

.text {
	line-height: 1.6;
	color: var(--color-text);
	opacity: 0.9;
}

.text a {
	color: var(--color-heading);
	text-decoration: underline;
	text-decoration-style: dotted;
	text-decoration-thickness: 1px;
	text-underline-offset: 2px;
	transition: opacity 0.2s ease;
}

.text a:hover {
	opacity: 0.7;
	text-decoration-style: solid;
}

.text code {
	background: var(--color-background-mute);
	color: var(--color-text);
	padding: 2px 6px;
	border-radius: 4px;
	font-family: monospace;
	font-size: 0.95em;
	border: 1px solid var(--color-border);
}

@media (max-width: 768px) {
	.welcome-item {
		flex-direction: column;
		text-align: center;
	}
	.icon-container {
		align-self: center;
	}
}
</style>