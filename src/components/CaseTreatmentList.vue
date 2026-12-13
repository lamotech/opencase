<template>
	<div class="opencase-treatments">
		<h3>{{ t('opencase', 'Politiske behandlinger af sagen') }}</h3>
		<ol class="opencase-treatments__list">
			<li v-for="h in treatments" :key="h.treatmentUuid">
				<strong>{{ h.committee?.name }}</strong> – {{ formatDateTime(h.meeting?.startsAt) }}
				<span :class="['opencase-treatments__badge', 'opencase-treatments__badge--' + tone(h.status)]">{{ h.statusLabel }}</span>
				<template v-if="!h.restricted">
					<div v-if="h.recommendation">
						<em>{{ t('opencase', 'Indstilling:') }}</em>
						<!-- markdownToHtml escapes all text (allow-list renderer), so v-html is safe -->
						<!-- eslint-disable-next-line vue/no-v-html -->
						<div class="opencase-treatments__rich" v-html="renderMarkdown(h.recommendation)" />
					</div>
					<p v-if="h.decision">
						<em>{{ t('opencase', 'Beslutning:') }}</em> {{ h.decision.label }}<span v-if="h.decision.text"> – {{ h.decision.text }}</span>
					</p>
					<a v-if="h.itemUuid"
						:href="itemUrl(h.itemUuid)"
						target="_blank"
						rel="noopener noreferrer">
						{{ t('opencase', 'Åbn punktet') }}
					</a>
				</template>
				<p v-else class="opencase-treatments__muted">
					{{ t('opencase', 'Du har ikke adgang til denne behandling.') }}
				</p>
			</li>
		</ol>
	</div>
</template>

<script>
import { generateUrl } from '@nextcloud/router'
import { markdownToHtml } from '../utils/openAgendaMarkdown.js'

const dateTimeFormat = new Intl.DateTimeFormat('da-DK', { dateStyle: 'long', timeStyle: 'short', timeZone: 'Europe/Copenhagen' })

/**
 * "Politiske behandlinger" tab: the case's political treatments in OpenAgenda,
 * styled as the matching tab on an agenda item in OpenAgenda.
 */
export default {
	name: 'CaseTreatmentList',

	props: {
		treatments: { type: Array, default: () => [] },
	},

	methods: {
		formatDateTime(ts) {
			return ts ? dateTimeFormat.format(new Date(ts * 1000)) : '–'
		},

		renderMarkdown(text) {
			return markdownToHtml(text)
		},

		itemUrl(uuid) {
			return generateUrl('/apps/openagenda/items/{uuid}', { uuid })
		},

		// Same colour scheme as OpenAgenda's StatusBadge
		tone(status) {
			switch (status) {
			case 'published':
			case 'agenda_published':
			case 'approved':
			case 'decided':
			case 'succeeded':
			case 'completed':
			case 'done':
				return 'success'
			case 'in_progress':
			case 'pending':
			case 'agenda_preparation':
				return 'warning'
			case 'submitted':
			case 'forwarded':
				return 'info'
			case 'failed':
			case 'rejected':
			case 'withdrawn':
			case 'overdue':
				return 'error'
			default:
				return 'neutral'
			}
		},
	},
}
</script>

<style scoped>
.opencase-treatments {
	margin-top: 8px;
}

.opencase-treatments h3 {
	font-size: 1.1em;
	font-weight: bold;
	margin: 12px 0 2px;
}

.opencase-treatments__list li {
	margin: 8px 0;
	padding: 6px 10px;
	border-left: 3px solid var(--color-border);
}

.opencase-treatments__list a {
	color: var(--color-primary-element);
	text-decoration: underline;
}

.opencase-treatments__muted {
	color: var(--color-text-maxcontrast);
	font-size: 0.9em;
}

/* Status badge (as OpenAgenda's StatusBadge) */
.opencase-treatments__badge {
	--tone: var(--color-text-maxcontrast);
	--tone-text: var(--color-main-text);
	display: inline-flex;
	align-items: center;
	gap: 5px;
	padding: 1px 8px;
	border-radius: var(--border-radius-pill, 16px);
	font-size: 0.85em;
	font-weight: 600;
	line-height: 1.6;
	white-space: nowrap;
	color: var(--tone-text);
	background: color-mix(in srgb, var(--tone) 16%, var(--color-main-background));
}

.opencase-treatments__badge::before {
	content: '';
	flex: 0 0 auto;
	width: 6px;
	height: 6px;
	border-radius: 50%;
	background: var(--tone);
}

.opencase-treatments__badge--success {
	--tone: var(--color-success);
	--tone-text: var(--color-success-text, var(--color-main-text));
}

.opencase-treatments__badge--warning {
	--tone: var(--color-warning);
	--tone-text: var(--color-warning-text, var(--color-main-text));
}

.opencase-treatments__badge--info {
	--tone: var(--color-info, var(--color-primary-element));
	--tone-text: var(--color-info-text, var(--color-main-text));
}

.opencase-treatments__badge--error {
	--tone: var(--color-error);
	--tone-text: var(--color-error-text, var(--color-main-text));
}

/* Recommendation markdown (as OpenAgenda's RichTextView) */
.opencase-treatments__rich {
	line-height: 1.5;
	overflow-wrap: anywhere;
}

.opencase-treatments__rich :deep(p) {
	margin: 0 0 0.6em;
}

.opencase-treatments__rich :deep(h4),
.opencase-treatments__rich :deep(h5),
.opencase-treatments__rich :deep(h6) {
	margin: 0.8em 0 0.3em;
	font-weight: bold;
}

.opencase-treatments__rich :deep(h4) {
	font-size: 1.15em;
}

.opencase-treatments__rich :deep(h5) {
	font-size: 1.05em;
}

.opencase-treatments__rich :deep(ul),
.opencase-treatments__rich :deep(ol) {
	margin: 0 0 0.6em;
	padding-inline-start: 1.6em;
}

.opencase-treatments__rich :deep(ul) {
	list-style: disc;
}

.opencase-treatments__rich :deep(ol) {
	list-style: decimal;
}

.opencase-treatments__rich :deep(li) {
	margin: 0;
	padding: 0;
	border: none;
}

.opencase-treatments__rich :deep(li.task) {
	list-style: none;
	margin-inline-start: -1.2em;
}

.opencase-treatments__rich :deep(a) {
	text-decoration: underline;
}

.opencase-treatments__rich :deep(blockquote) {
	margin: 0 0 0.6em;
	padding-inline-start: 1em;
	border-inline-start: 3px solid var(--color-border-dark);
	color: var(--color-text-maxcontrast);
}

.opencase-treatments__rich :deep(pre) {
	background: var(--color-background-dark);
	padding: 8px;
	border-radius: var(--border-radius);
	white-space: pre-wrap;
}

.opencase-treatments__rich :deep(code) {
	font-family: monospace;
}

.opencase-treatments__rich :deep(table) {
	border-collapse: collapse;
	margin: 0 0 0.6em;
}

.opencase-treatments__rich :deep(th),
.opencase-treatments__rich :deep(td) {
	border: 1px solid var(--color-border-dark);
	padding: 4px 8px;
	text-align: start;
}

.opencase-treatments__rich :deep(.callout) {
	background: var(--color-primary-element-light);
	border-inline-start: 4px solid var(--color-primary-element);
	padding: 6px 12px;
	margin: 0 0 0.6em;
	border-radius: var(--border-radius);
}

.opencase-treatments__rich :deep(.callout-warn) {
	background: var(--color-warning-hover, #fff3cd);
	border-color: var(--color-warning);
}

.opencase-treatments__rich :deep(.callout-error) {
	background: var(--color-error-hover, #fde8e8);
	border-color: var(--color-error);
}

.opencase-treatments__rich :deep(.callout-success) {
	background: var(--color-success-hover, #e6f4ea);
	border-color: var(--color-success);
}

.opencase-treatments__rich > :deep(:last-child) {
	margin-bottom: 0;
}
</style>
