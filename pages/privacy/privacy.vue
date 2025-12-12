<template>
	<view class="privacy-page">
		<!-- Header Section -->
		<view class="header-section">
			<view class="header-nav">
				<text class="nav-link" @click="goHome">首页</text>
				<text class="nav-link">隐私政策</text>
				<text class="nav-link" @click="goTerms">服务条款</text>
				<text class="nav-link" @click="goSupport">技术支持</text>
			</view>
			<view class="header-title">隐私政策</view>
		</view>

		<!-- Content Section -->
		<view class="content-section">
			<view class="content-wrapper">
				<text class="main-title">隐私政策</text>
				
				<view class="intro-text">
					<text>辽宁知了软件科技有限公司（以下简称"我们"）深知保护您隐私的重要性。本隐私政策说明了当您使用 CrushCheck 应用（"应用"、"软件"或"服务"）时，我们将收集您的哪些信息，以及如何使用、存储和保护这些信息。本政策适用于所有服务场景，包括截图上传、AI分析、报告存储和分享等。</text>
				</view>

				<view class="section">
					<text class="section-title">一、隐私政策适用范围</text>
					<view class="section-content">
						<text>本隐私政策适用于辽宁知了软件科技有限公司及其 CrushCheck 应用。本政策涵盖所有服务场景，包括但不限于：</text>
						<text>• 截图上传</text>
						<text>• AI分析</text>
						<text>• 报告存储</text>
						<text>• 信息分享</text>
					</view>
				</view>

				<view class="section">
					<text class="section-title">二、个人信息收集与使用</text>
					<view class="section-content">
						<text class="subsection-title">1. 必要信息收集</text>
						<text>（1）账户信息：在您登录时，我们会获取您的昵称、头像等公开授权信息，用于创建账户和身份识别。</text>
						<text>（2）上传截图：您上传的截图仅用于AI可信度指数分析，我们不会将截图用于其他用途。</text>
					</view>
					<view class="section-content">
						<text class="subsection-title">2. 信息使用方式</text>
						<text>（1）我们使用OCR技术提取截图中的文字内容，并运用图像识别技术分析截图内容。</text>
						<text>（2）结合本地合规数据集，集生成分析结果。所有数据处理均在加密环境下进行。</text>
						<text>（3）分析报告仅向您本人展示，不会向第三方披露。</text>
					</view>
					<view class="section-content">
						<text class="subsection-title">3. 自动信息收集</text>
						<text>在使用过程中，我们会自动收集技术信息，如操作系统版本、网络状态等，用于提升分析响应速度。此类数据不与您的个人身份信息关联。</text>
					</view>
				</view>

				<view class="section">
					<text class="section-title">三、信息存储与保护</text>
					<view class="section-content">
						<text class="subsection-title">1. 云端加密存储</text>
						<text>我们采用云端加密存储技术，您的分析报告及其他数据均经过哈希处理，采用端到端加密方式保存，符合《个人信息保护法》的要求。</text>
					</view>
					<view class="section-content">
						<text class="subsection-title">2. 用户自主删除</text>
						<text>您可以自主删除您的个人数据，删除后的数据无法恢复。</text>
					</view>
					<view class="section-content">
						<text class="subsection-title">3. 严格安全体系</text>
						<text>我们建立了严格的安全防护体系，禁止员工私自访问用户数据，防止信息泄露、篡改或丢失。</text>
					</view>
				</view>

				<view class="section">
					<text class="section-title">四、信息共享与披露</text>
					<view class="section-content">
						<text class="subsection-title">1. 不出售或出租</text>
						<text>我们不会向第三方出售或出租您的用户信息。仅在以下情况下，我们可能会有限度地披露您的信息：</text>
						<text>（1）获得您的明确授权；</text>
						<text>（2）根据法律法规规定或应司法、行政机关依法要求；</text>
						<text>（3）为保护我们的合法权益、用户安全或公共利益免受损害。</text>
					</view>
				</view>

				<view class="section">
					<text class="section-title">五、用户权利与操作方式</text>
					<view class="section-content">
						<text class="subsection-title">1. 用户操作</text>
						<text>您可以在"我的"页面查看您的个人账户信息、查询历史和分析报告，并可自主导出或删除相关数据。</text>
					</view>
					<view class="section-content">
						<text class="subsection-title">2. 举报滥用</text>
						<text>如发现个人信息被不当使用，您可通过官方渠道进行投诉或反馈，我们将在15个工作日内响应并处理。</text>
					</view>
				</view>

				<view class="section">
					<text class="section-title">六、隐私政策更新</text>
					<view class="section-content">
						<text>我们可能会根据产品迭代或法律法规变化更新本隐私政策。更新后的政策将在应用内公开发布，公告期满后生效。如您继续使用我们的服务，即视为您接受更新后的政策。</text>
					</view>
				</view>

				<view class="section">
					<text class="section-title">七、联系我们</text>
					<view class="section-content">
						<text>如果您对本隐私政策有任何疑问，请通过以下方式联系我们：</text>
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
		goTerms() {
			uni.navigateTo({
				url: '/pages/terms/terms',
				fail: () => {
					uni.reLaunch({
						url: '/pages/terms/terms'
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
.privacy-page {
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
	margin-top: 20rpx;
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

.subsection-title {
	font-weight: bold;
	font-size: 30rpx;
	margin-top: 30rpx !important;
	margin-bottom: 20rpx !important;
	color: #000000;
	display: block;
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
