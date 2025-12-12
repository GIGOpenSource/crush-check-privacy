<template>
	<view class="support-page">
		<!-- Header Section -->
		<view class="header-section">
			<view class="header-nav">
				<text class="nav-link" @click="goHome">首页</text>
				<text class="nav-link" @click="goPrivacy">隐私政策</text>
				<text class="nav-link" @click="goTerms">服务条款</text>
				<text class="nav-link">技术支持</text>
				
			</view>
			<view class="header-title">技术支持</view>
		</view>

		<!-- Content Section -->
		<view class="content-section">
			<view class="content-wrapper">
				<text class="main-title">技术支持</text>
				
				<view class="intro-text">
					<text>我们致力于为您提供最好的技术支持服务。如果您在使用 CrushCheck 应用时遇到任何问题，请查看以下常见问题解答或联系我们。</text>
				</view>

				<view class="section">
					<text class="section-title">常见问题</text>
					
					<view class="faq-item">
						<text class="faq-question">1. 如何使用资料智能解析功能？</text>
						<view class="faq-answer">
							<text>打开 CrushCheck 应用，进入主页面，选择"资料智能解析"功能，上传您要分析的截图或图片，应用将自动进行AI分析并生成评估报告。</text>
						</view>
					</view>

					<view class="faq-item">
						<text class="faq-question">2. 为什么上传图片后无法进行分析？</text>
						<view class="faq-answer">
							<text>请确保：</text>
							<text>• 图片格式正确（支持 JPG、PNG 等常见格式）</text>
							<text>• 图片清晰可读</text>
							<text>• 网络连接正常</text>
							<text>• 应用已获得相册访问权限</text>
						</view>
					</view>

					<view class="faq-item">
						<text class="faq-question">3. 如何查看历史分析记录？</text>
						<view class="faq-answer">
							<text>在应用主页面点击"我的"或"历史记录"选项，您可以查看所有过往的分析记录和报告。</text>
						</view>
					</view>

					<view class="faq-item">
						<text class="faq-question">4. 应用支持哪些设备？</text>
						<view class="faq-answer">
							<text>CrushCheck 目前支持 iOS 设备，需要 iOS 13.0 或更高版本。建议使用 iPhone 6s 或更新型号的设备以获得最佳体验。</text>
						</view>
					</view>

					<view class="faq-item">
						<text class="faq-question">5. 数据会存储在哪里？</text>
						<view class="faq-answer">
							<text>您的分析数据主要存储在您的设备上，部分数据可能会同步到 iCloud（如果启用）。我们不会将您的个人数据传输给第三方。有关详细信息，请参阅我们的隐私政策。</text>
						</view>
					</view>

					<view class="faq-item">
						<text class="faq-question">6. 答案之书功能如何使用？</text>
						<view class="faq-answer">
							<text>进入"答案之书"功能，输入您的问题或困惑，应用将为您提供暖心的解答和建议。此功能仅供娱乐参考，请理性看待结果。</text>
						</view>
					</view>
				</view>

				<view class="section">
					<text class="section-title">联系我们</text>
					<view class="contact-info">
						<view class="contact-item">
							<text class="contact-label">电子邮件：</text>
							<text class="contact-value">yangborandesign@gmail.com</text>
						</view>
						<view class="contact-item">
							<text class="contact-label">工作时间：</text>
							<text class="contact-value">周一至周五：9:00 - 18:00（国内时间）</text>
						</view>
						<view class="contact-item">
							<text class="contact-label">响应时间：</text>
							<text class="contact-value">我们会在24-48小时内回复您的询问</text>
						</view>
					</view>
				</view>

				<view class="section">
					<text class="section-title">故障排除</text>
					<view class="troubleshooting-list">
						<view class="troubleshooting-item">
							<text class="troubleshooting-title">应用崩溃或无法启动</text>
							<text>• 尝试重启应用</text>
							<text>• 检查是否有应用更新</text>
							<text>• 重启您的设备</text>
							<text>• 如果问题持续，请卸载并重新安装应用</text>
						</view>
						<view class="troubleshooting-item">
							<text class="troubleshooting-title">数据同步问题</text>
							<text>• 检查网络连接</text>
							<text>• 确保 iCloud 同步已启用</text>
							<text>• 尝试手动刷新数据</text>
						</view>
						<view class="troubleshooting-item">
							<text class="troubleshooting-title">图片上传或分析失败</text>
							<text>• 检查网络连接是否正常</text>
							<text>• 确认图片格式和大小符合要求</text>
							<text>• 检查应用是否已获得相册访问权限</text>
							<text>• 尝试重新启动应用或重启设备</text>
						</view>
					</view>
				</view>

				<view class="section">
					<text class="section-title">反馈和建议</text>
					<view class="section-content">
						<text>我们非常重视您的反馈和建议。如果您有任何想法或建议来改进 CrushCheck，请通过电子邮件联系我们。您的意见对我们非常重要！</text>
					</view>
				</view>
			</view>
		</view>
	</view>
</template>

<script>
export default {
	data() {
		return {
		}
	},
	onLoad() {
	},
	methods: {
		goHome() {
			uni.reLaunch({
				url: '/pages/index/index'
			});
		},
		goPrivacy() {
			uni.navigateTo({
				url: '/pages/privacy/privacy',
				fail: () => {
					uni.reLaunch({
						url: '/pages/privacy/privacy'
					});
				}
			});
		},
		goTerms() {
			uni.navigateTo({
				url: '/pages/terms/terms',
				fail: () => {
					uni.reLaunch({
						url: '/pages/terms/terms'
					});
				}
			});
		}
	}
}
</script>

<style scoped>
.support-page {
	min-height: 100vh;
	background-color: #ffffff;
}

/* Header Section */
.header-section {
	background: linear-gradient(135deg, #4a4a4a 0%, #2d2d2d 100%);
	padding: 40rpx 30rpx 80rpx;
	padding-top: calc(40rpx + var(--status-bar-height, 0px));
	position: relative;
	overflow: hidden;
}

.header-nav {
	display: flex;
	justify-content: flex-end;
	align-items: center;
	gap: 30rpx;
	margin-bottom: 60rpx;
	position: relative;
	z-index: 1;
}

.nav-link {
	color: #ffffff;
	font-size: 28rpx;
	cursor: pointer;
	transition: opacity 0.3s;
	position: relative;
	padding-bottom: 5rpx;
}

.nav-link.active {
	font-weight: bold;
	opacity: 1;
}

.nav-link.active::after {
	content: '';
	position: absolute;
	bottom: 0;
	left: 0;
	right: 0;
	height: 3rpx;
	background-color: #ff0000;
}

.nav-link:not(.active) {
	opacity: 0.8;
}

.search-icon {
	color: #ffffff;
	font-size: 32rpx;
	margin-left: 20rpx;
}

.header-section::before {
	content: '';
	position: absolute;
	top: 0;
	left: 0;
	right: 0;
	bottom: 0;
	background: 
		radial-gradient(circle at 20% 30%, rgba(60, 60, 60, 0.8) 0%, transparent 50%),
		radial-gradient(circle at 80% 70%, rgba(40, 40, 40, 0.6) 0%, transparent 50%);
	pointer-events: none;
}

.header-title {
	color: #ffffff;
	font-size: 72rpx;
	font-weight: 300;
	text-align: center;
	letter-spacing: 2rpx;
	position: relative;
	z-index: 1;
}

/* Content Section */
.content-section {
	background-color: #ffffff;
	padding: 60rpx 40rpx;
}

.content-wrapper {
	max-width: 1200rpx;
	margin: 0 auto;
}

.main-title {
	display: block;
	font-size: 48rpx;
	font-weight: bold;
	color: #000000;
	margin-bottom: 40rpx;
	letter-spacing: 2rpx;
}

.intro-text {
	margin-bottom: 50rpx;
}

.intro-text text {
	display: block;
	font-size: 30rpx;
	line-height: 1.8;
	color: #333333;
	margin-bottom: 20rpx;
}

.section {
	margin-bottom: 50rpx;
}

.section-title {
	display: block;
	font-size: 36rpx;
	font-weight: bold;
	color: #000000;
	margin-bottom: 30rpx;
}

.faq-item {
	margin-bottom: 40rpx;
	padding-bottom: 30rpx;
	border-bottom: 1rpx solid #e0e0e0;
}

.faq-question {
	display: block;
	font-size: 32rpx;
	font-weight: bold;
	color: #000000;
	margin-bottom: 20rpx;
}

.faq-answer {
	margin-top: 15rpx;
}

.faq-answer text {
	display: block;
	font-size: 28rpx;
	line-height: 1.8;
	color: #333333;
	margin-bottom: 10rpx;
}

.contact-info {
	margin-top: 20rpx;
}

.contact-item {
	margin-bottom: 25rpx;
}

.contact-label {
	font-size: 30rpx;
	font-weight: bold;
	color: #000000;
	margin-right: 15rpx;
}

.contact-value {
	font-size: 28rpx;
	color: #333333;
}

.troubleshooting-list {
	margin-top: 20rpx;
}

.troubleshooting-item {
	margin-bottom: 35rpx;
	padding: 25rpx;
	background-color: #f5f5f5;
	border-radius: 10rpx;
}

.troubleshooting-title {
	display: block;
	font-size: 30rpx;
	font-weight: bold;
	color: #000000;
	margin-bottom: 15rpx;
}

.troubleshooting-item text {
	display: block;
	font-size: 28rpx;
	line-height: 1.8;
	color: #333333;
	margin-bottom: 10rpx;
	margin-left: 20rpx;
}

.section-content {
	margin-top: 20rpx;
}

.section-content text {
	display: block;
	font-size: 28rpx;
	line-height: 1.8;
	color: #333333;
}

/* Responsive adjustments */
@media screen and (max-width: 750rpx) {
	.header-title {
		font-size: 56rpx;
	}
	
	.content-section {
		padding: 40rpx 30rpx;
	}
}
</style>
