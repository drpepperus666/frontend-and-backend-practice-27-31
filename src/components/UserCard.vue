<template>
	<div class="user-card" :class="user.role">
		<h3>{{ user.name }}</h3>
		<p>Email: {{ user.email }}</p>
		<p>Роль: {{ user.role }}</p>
		<p>Статус: {{ isActive ? 'Активен' : 'Неактивен' }}</p>
		
		<slot name="actions"></slot>
		
		<slot>
			<p>Нет дополнительной информации</p>
		</slot>
	</div>
</template>

<script>
export default {
	name: 'UserCard',
	props: {
		user: {
			type: Object,
			required: true,
			validator: value => {
				return value.name && value.email
			},
		},
		isActive: {
			type: Boolean,
			default: false,
		},
	},
	data() {
		return {
			localClicks: 0,
		}
	},
	methods: {
		handleClick() {
			this.localClicks++
			this.$emit('user-clicked', this.user)
		},
	},
}
</script>

<style scoped>
/* Основные стили карточки */
.user-card {
	background: linear-gradient(145deg, #ffffff 0%, #fafafa 100%);
	border: 1px solid #e5e5e5;
	border-radius: 12px;
	padding: 20px;
	margin: 12px;
	box-shadow: 0 4px 12px rgba(0, 0, 0, 0.05);
	transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
	cursor: pointer;
	position: relative;
	overflow: hidden;
}

.user-card::before {
	content: '';
	position: absolute;
	top: 0;
	left: 0;
	right: 0;
	height: 4px;
	background: #333;
	transform: scaleX(0);
	transition: transform 0.3s ease;
}

.user-card:hover {
	transform: translateY(-4px);
	box-shadow: 0 8px 24px rgba(0, 0, 0, 0.1);
	border-color: #ccc;
}

.user-card:hover::before {
	transform: scaleX(1);
}

/* Активность карточки */
.user-active {
	border-left: 4px solid #4CAF50;
}

.user-inactive {
	border-left: 4px solid #9E9E9E;
	opacity: 0.9;
}

.user-inactive:hover {
	opacity: 1;
}

/* Заголовок карточки */
.card-header {
	display: flex;
	align-items: center;
	gap: 16px;
	margin-bottom: 20px;
	padding-bottom: 16px;
	border-bottom: 1px solid #eee;
}

/* Аватар пользователя */
.user-avatar {
	position: relative;
	flex-shrink: 0;
}

.avatar-placeholder {
	width: 56px;
	height: 56px;
	background: linear-gradient(135deg, #333 0%, #666 100%);
	color: white;
	border-radius: 50%;
	display: flex;
	align-items: center;
	justify-content: center;
	font-size: 18px;
	font-weight: 600;
	box-shadow: 0 3px 6px rgba(0, 0, 0, 0.15);
}

.status-indicator {
	position: absolute;
	bottom: 0;
	right: 0;
	width: 14px;
	height: 14px;
	border: 2px solid white;
	border-radius: 50%;
	box-shadow: 0 2px 4px rgba(0, 0, 0, 0.2);
}

.status-indicator.active {
	background: #4CAF50;
}

.status-indicator.inactive {
	background: #9E9E9E;
}

/* Информация о пользователе */
.user-info {
	flex-grow: 1;
}

.user-name {
	font-size: 18px;
	font-weight: 600;
	color: #222;
	margin: 0 0 8px 0;
	line-height: 1.3;
}

/* Бейдж роли */
.user-badge {
	display: inline-block;
	padding: 4px 12px;
	border-radius: 20px;
	font-size: 12px;
	font-weight: 600;
	letter-spacing: 0.5px;
	text-transform: uppercase;
}

.user-badge.admin {
	background: linear-gradient(135deg, #333 0%, #666 100%);
	color: white;
}

.user-badge.manager {
	background: linear-gradient(135deg, #555 0%, #888 100%);
	color: white;
}

.user-badge.user {
	background: linear-gradient(135deg, #777 0%, #aaa 100%);
	color: white;
}

/* Контент карточки */
.card-content {
	margin-bottom: 20px;
}

.info-row {
	display: flex;
	align-items: center;
	justify-content: space-between;
	padding: 10px 0;
	border-bottom: 1px solid #f5f5f5;
}

.info-row:last-child {
	border-bottom: none;
}

.info-label {
	display: flex;
	align-items: center;
	gap: 8px;
	color: #666;
	font-size: 14px;
	font-weight: 500;
}

.info-label .icon {
	font-size: 14px;
	opacity: 0.8;
}

.info-value {
	color: #222;
	font-weight: 500;
	font-size: 14px;
	text-align: right;
	max-width: 60%;
	word-break: break-word;
}

.text-success {
	color: #4CAF50;
}

.text-muted {
	color: #9E9E9E;
}

/* Счетчик кликов */
.clicks-counter {
	display: flex;
	align-items: center;
	justify-content: center;
	gap: 8px;
	margin-top: 16px;
	padding: 10px;
	background: #f8f8f8;
	border-radius: 8px;
	color: #666;
	font-size: 13px;
	font-weight: 500;
	animation: pulse 0.5s ease;
}

@keyframes pulse {
	0% { transform: scale(0.95); }
	50% { transform: scale(1.05); }
	100% { transform: scale(1); }
}

/* Слот действий */
.default-actions {
	display: flex;
	gap: 10px;
	margin-bottom: 16px;
}

.action-btn {
	flex: 1;
	display: flex;
	align-items: center;
	justify-content: center;
	gap: 8px;
	padding: 10px 16px;
	border: none;
	border-radius: 6px;
	font-size: 13px;
	font-weight: 600;
	cursor: pointer;
	transition: all 0.2s ease;
	text-transform: uppercase;
	letter-spacing: 0.3px;
}

.action-btn:hover {
	transform: translateY(-2px);
	box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
}

.action-btn:active {
	transform: translateY(0);
}

.view-btn {
	background: #fff;
	color: #333;
	border: 2px solid #e0e0e0;
}

.view-btn:hover {
	background: #f8f8f8;
	border-color: #ccc;
	color: #222;
}

.edit-btn {
	background: linear-gradient(135deg, #444 0%, #666 100%);
	color: white;
	border: none;
}

.edit-btn:hover {
	background: linear-gradient(135deg, #333 0%, #555 100%);
}

.btn-icon {
	font-size: 14px;
}

/* Футер карточки */
.card-footer {
	margin-top: 16px;
	padding-top: 16px;
	border-top: 1px solid #eee;
}

.empty-slot {
	display: flex;
	align-items: center;
	justify-content: center;
	gap: 8px;
	padding: 12px;
	background: #f9f9f9;
	border-radius: 6px;
	color: #888;
	font-size: 13px;
	text-align: center;
}

.empty-slot .icon {
	font-size: 14px;
	opacity: 0.7;
}

.empty-text {
	font-style: italic;
}

/* Адаптивность */
@media (max-width: 640px) {
	.user-card {
		padding: 16px;
		margin: 8px 0;
	}
	
	.card-header {
		flex-direction: column;
		text-align: center;
		gap: 12px;
	}
	
	.user-info {
		text-align: center;
	}
	
	.default-actions {
		flex-direction: column;
	}
	
	.action-btn {
		width: 100%;
	}
	
	.info-row {
		flex-direction: column;
		align-items: flex-start;
		gap: 4px;
	}
	
	.info-value {
		text-align: left;
		max-width: 100%;
	}
}

/* Анимации для hover эффектов */
.user-card {
	animation: cardAppear 0.5s ease;
}

@keyframes cardAppear {
	from {
		opacity: 0;
		transform: translateY(20px);
	}
	to {
		opacity: 1;
		transform: translateY(0);
	}
}
</style>