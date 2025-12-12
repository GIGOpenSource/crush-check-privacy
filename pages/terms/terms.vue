<template>
	<view class="terms-page">
		<!-- Header Section -->
		<view class="header-section">
			<view class="header-nav">
				<text class="nav-link" @click="goHome">首页</text>
				<text class="nav-link" @click="goPrivacy">隐私政策</text>
				<text class="nav-link">服务条款</text>
				<text class="nav-link" @click="goSupport">技术支持</text>
			</view>
			<view class="header-title">服务条款</view>
		</view>

		<!-- Content Section -->
		<view class="content-section">
			<view class="content-wrapper">
				<text class="main-title">服务条款</text>
				
				<view class="intro-text">
					<text>欢迎使用 CrushCheck 应用。本服务条款（"条款"）构成您与辽宁知了科技有限责任公司（"我们"、"我们的"或"本公司"）之间关于使用 CrushCheck 移动应用程序（"应用"或"服务"）的具有法律约束力的协议。通过下载、安装、访问或使用本应用，您同意受本条款的约束。如果您不同意本条款，请不要使用本应用。</text>
				</view>

				<view class="section">
					<text class="section-title">1. 接受条款</text>
					<view class="section-content">
						<text>通过访问或使用本应用，您确认您已阅读、理解并同意受本服务条款的约束。如果您不同意本条款的任何部分，您无权使用本服务。</text>
					</view>
				</view>

				<view class="section">
					<text class="section-title">2. 服务描述</text>
					<view class="section-content">
						<text>CrushCheck 是一款趣味社交测试工具应用，提供以下功能：</text>
						<text>• 资料智能解析与渣度评估</text>
						<text>• 答案之书暖心解惑</text>
					</view>
				</view>

				<view class="section">
					<text class="section-title">3. 使用资格</text>
					<view class="section-content">
						<text>您必须年满16周岁才能使用本服务。如果您未满16周岁，您必须获得父母或监护人的同意才能使用本服务。使用本服务即表示您声明并保证您符合此资格要求。</text>
					</view>
				</view>

				<view class="section">
					<text class="section-title">4. 用户账户</text>
					<view class="section-content">
						<text>某些功能可能需要您创建账户。您有责任：</text>
						<text>• 提供准确、完整和最新的信息</text>
						<text>• 维护账户信息的准确性和安全性</text>
						<text>• 对您账户下的所有活动负责</text>
						<text>• 立即通知我们任何未经授权的使用</text>
					</view>
				</view>

				<view class="section">
					<text class="section-title">5. 可接受使用</text>
					<view class="section-content">
						<text>您同意不会：</text>
						<text>• 以任何非法方式使用本服务</text>
						<text>• 侵犯他人的知识产权</text>
						<text>• 传输任何病毒、恶意软件或其他有害代码</text>
						<text>• 尝试未经授权访问本服务或其相关系统</text>
						<text>• 干扰或破坏本服务的正常运行</text>
					</view>
				</view>

				<view class="section">
					<text class="section-title">6. 知识产权</text>
					<view class="section-content">
						<text>本应用及其所有内容，包括但不限于文本、图形、徽标、图标、图像、音频剪辑、数字下载和数据汇编，均为本公司的财产或已获得许可，受版权、商标和其他知识产权法保护。</text>
					</view>
				</view>

				<view class="section">
					<text class="section-title">7. 服务修改和终止</text>
					<view class="section-content">
						<text>我们保留随时修改、暂停或终止本服务或其任何部分的权利，无论是否事先通知。我们不对任何修改、暂停或终止承担责任。</text>
					</view>
				</view>

				<view class="section">
					<text class="section-title">8. 免责声明</text>
					<view class="section-content">
						<text>本软件所有服务均为趣味娱乐性质，测试结果仅供参考，用户应理性看待，因依赖本软件内容做出的任何决策及引发的后果，均由用户自行承担。</text>
					</view>
					<view class="section-content">
						<text>因网络攻击、第三方软件干扰、用户自身设备故障等非我们原因导致用户遭受损失的，我们不承担赔偿责任，但将尽力协助用户排查问题。</text>
					</view>
					<view class="section-content">
						<text>不可抗力（包括但不限于自然灾害、战争、政策调整等）导致本软件服务无法正常提供的，我们可暂停或终止服务，无需承担违约责任。</text>
					</view>
					<view class="section-content">
						<text>在法律允许的最大范围内，本服务按"现状"和"可用"基础提供，不提供任何明示或暗示的保证。我们不保证本服务将不间断、及时、安全或无错误。</text>
					</view>
				</view>

				<view class="section">
					<text class="section-title">9. 联系我们</text>
					<view class="section-content">
						<text>如果您对本服务条款有任何疑问，请通过以下方式联系我们：</text>
						<text>公司名称：辽宁知了科技有限责任公司</text>
						<text>公司邮箱：yangborandesign@gmail.com</text>
						<text>联系电话：15711514421</text>
						<text>工作时间：周一至周五 9:00 - 18:00（国内时间）</text>
						<text>响应时间：我们会在24-48小时内回复您的询问</text>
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
			lastUpdated: '2024-01-01'
		}
	},
	onLoad() {
		const now = new Date();
		this.lastUpdated = now.toISOString().split('T')[0];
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
		goSupport() {
			uni.navigateTo({
				url: '/pages/support/support',
				fail: () => {
					uni.reLaunch({
						url: '/pages/support/support'
					});
				}
			});
		}
	}
}
</script>

<style scoped>
.terms-page {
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
	margin-top: 40rpx;
	padding-bottom: 15rpx;
	border-bottom: 2rpx solid #e0e0e0;
}

.section-title:first-child {
	margin-top: 0;
}

.section-content {
	margin-bottom: 30rpx;
}

.section-content text {
	display: block;
	font-size: 28rpx;
	line-height: 2;
	color: #333333;
	margin-bottom: 15rpx;
	text-indent: 0;
}

.section-content text:first-child {
	margin-top: 0;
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
