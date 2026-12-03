---
layout: page
title: 支持
permalink: /zh/support/
ref: /support/
lang: zh
lede: 常见问题解答，以及直接联系 Motoor 开发者的渠道。
description: 常见问题解答，以及直接联系 Motoor 开发者的渠道。
---
{% assign dev = site.developer %}
{% assign t = site.data.i18n[page.lang] %}

<div class="mt-contact">
  <h2 class="mt-contact__title">联系我们</h2>
  <p style="margin:0">发送电子邮件至 <a href="mailto:{{ dev.email }}">{{ dev.email }}</a>，你将在{{ t.ui.response_time }}收到回复。如能附上你的手机型号、使用的是 Android 还是 iOS，以及 <strong>设置 → 关于</strong> 中显示的 Motoor 版本号，会很有帮助。</p>
  <a class="mt-btn mt-btn--filled mt-btn--small" href="mailto:{{ dev.email }}?subject=Motoor%20support">{% include icon.html name="mail" %}发送邮件获取支持</a>
</div>

## 常见问题

<details class="mt-faq">
<summary>需要账户吗？</summary>
<div>
<p>需要。登记车辆前需要先登录，你的记录本也通过账户备份。首次使用时，点按 <strong>开始使用</strong>，用 Google、Apple（iOS）或电子邮件登录，选择单位和货币，然后登记第一辆车。在新手机上，点按 <strong>登录</strong>，你的记录本就会恢复。</p>
</div>
</details>

<details class="mt-faq">
<summary>手机上收不到提醒</summary>
<div>
<p>确认车辆的提醒后，Motoor 会立即请求通知权限。如果通知已关闭，<strong>提醒</strong> 标签页会显示一条横幅：点按 <strong>开启</strong> 即可打开手机设置，允许 Motoor 发送通知。在 Android 上，有些手机为了省电还会阻止应用在后台运行：打开 <strong>设置 → 应用 → Motoor → 电池</strong>，然后选择 <strong>不受限制</strong>。即使关闭了通知，提醒也始终会显示在应用内的 <strong>提醒</strong> 标签页中。</p>
</div>
</details>

<details class="mt-faq">
<summary>Motoor 如何判断保养何时到期？</summary>
<div>
<p>添加车辆时，Motoor 会根据车辆的品牌、类别和动力系统推荐一套保养计划，每个项目按里程或日期到期，以先到者为准。每个项目都会显示其间隔的来源。在任何方案下，你都可以取消勾选不需要的项目。使用 Premium，你还可以重命名项目、更改间隔以及添加自己的项目。请通过记录加油或保养来保持里程数据最新，这样按里程计算的提醒才会准确。</p>
</div>
</details>

<details class="mt-faq">
<summary>税费、保险和驾照提醒如何运作？</summary>
<div>
<p>打开 <strong>提醒</strong> 标签页并点按 <strong>添加提醒</strong>，或在车辆页面中添加。税费、保险、年检和驾照提醒在任何方案下均免费。输入到期日和重复频率，例如每年。当你以“税费”“保险”或“年检”类别将付款记录为费用时，Motoor 会根据上一个到期日推算下一个到期日，因此提前或延后付款都不会使其偏移。驾照属于你本人而非某辆车，显示在 <strong>我</strong> 下。Motoor 会提前提醒你（在 <strong>设置 → 续期提前提醒</strong> 中设置，默认提前 30 天），并在到期当天再次提醒。</p>
</div>
</details>

<details class="mt-faq">
<summary>Motoor 能把续期日期添加到我的日历吗？</summary>
<div>
<p>可以，所有套餐均可使用。打开<strong>设置 → 将续期添加到日历</strong>，允许访问日历，然后选择一个日历。在 iPhone 上，请允许完全访问日历，以便 Motoor 移动和移除它的日程。如果你选择 Google 账号的日历，这些日期也会显示在你其他设备上的 Google 日历中。Motoor 会为每项税费、保险、年检、驾照及其他续期添加一个全天日程，并在你缴费或续期时移动它。日程本身不带提醒，因为 Motoor 已经会提醒你。保养提醒不会添加，因为它们取决于你的行驶里程，而不是固定日期。如需移除这些日程，关闭开关并选择<strong>移除</strong>。</p>
</div>
</details>

<details class="mt-faq">
<summary>我购买了 Premium，但没有解锁</summary>
<div>
<p>请在登录购买时所用的同一个账户的情况下，打开 <strong>设置 → Premium → 恢复购买</strong>。如果仍然无效，请将 Google Play 或 App Store 收据上的订单号通过电子邮件发给我们。</p>
</div>
</details>

<details class="mt-faq">
<summary>如何取消 Premium？</summary>
<div>
<p>订阅由应用商店管理，而不是由 Motoor 管理。</p>
<ul>
<li><strong>Android：</strong>打开 Play 商店，点按你的头像，然后依次选择 <strong>付款和订阅 → 订阅 → Motoor → 取消订阅</strong>。</li>
<li><strong>iOS：</strong>打开 <strong>设置</strong>，点按你的姓名，然后依次选择 <strong>订阅 → Motoor → 取消订阅</strong>。</li>
</ul>
<p>当前计费周期结束后，Free 版的限制将重新适用，但不会删除任何内容。你的第一辆车仍保持可用（你也可以选择另一辆），其他车辆将变为只读，直到你重新订阅。所有记录和附件都会保留在你的手机和备份中。</p>
</div>
</details>

<details class="mt-faq">
<summary>可以退款吗？</summary>
<div>
<p>退款由你购买时所用的应用商店处理。在 Android 上，请通过 <a href="https://support.google.com/googleplay/answer/2479637">Google Play 退款页面</a>申请。在 iOS 上，请使用 <a href="https://reportaproblem.apple.com">reportaproblem.apple.com</a>。</p>
</div>
</details>

<details class="mt-faq">
<summary>我的记录本有备份吗？</summary>
<div>
<p>有，Free 和 Premium 都会自动备份。只要你在线，你的车辆、记录、提醒、附件和收据就会备份到我们的服务器。在新手机上，使用同一个账户登录，你的记录本就会恢复。详情请参阅<a href="{{ '/zh/privacy/' | relative_url }}">隐私政策</a>。</p>
</div>
</details>

<details class="mt-faq">
<summary>可以给记录和提醒添加收据或照片吗？</summary>
<div>
<p>可以，按需添加。记录或编辑加油、保养或费用条目时，或添加、编辑提醒时，点按<strong>拍照</strong>或<strong>添加文件</strong>，即可把收据、发票、保单或驾照照片一起保存（图片或 PDF，每个最大 10 MB）。Free 每条记录或提醒可添加 1 个文件，Premium 最多 5 个。保存表单时文件会存到手机上，联网后自动上传。</p>
</div>
</details>

<details class="mt-faq">
<summary>Motoor 可以离线使用吗？</summary>
<div>
<p>可以。你的记录本存储在手机上，因此无需联网即可记录加油、保养和费用，查看历史并接收提醒。重新联网后，更改会自动备份。登录、扫描收据、分享和转让车辆需要联网。</p>
</div>
</details>

<details class="mt-faq">
<summary>我有一个想法，或者发现了一个错误</summary>
<div>
<p>请发送电子邮件至 <a href="mailto:{{ dev.email }}">{{ dev.email }}</a>。如果是错误，请说明你做了什么、你预期的结果以及实际发生了什么。附上截图会很有帮助。</p>
</div>
</details>

## 删除你的数据 {#delete-your-data}

删除账户会将你的记录本从手机上移除，并在 {{ site.privacy.deletion_grace_days }} 天后从我们的服务器上永久删除。有两种删除方式。

**在应用内：** 打开 **设置 → 个人资料 → 删除账户** 并确认。你的账户会立即被锁定，所有分享链接都会失效。

**不使用应用：** 使用你登录时所用的电子邮件地址，发送主题为“Delete my account”（删除我的账户）的邮件至 [{{ dev.email }}](mailto:{{ dev.email }}?subject=Delete%20my%20account)。我们会在{{ t.ui.response_time }}通过电子邮件确认并安排删除，之后的流程与在应用内删除相同。

接下来会发生什么：

1. **在 {{ site.privacy.deletion_grace_days }} 天内你可以改变主意。** 登录 Motoor 并选择**恢复**。你的记录本会恢复原样。
2. **{{ site.privacy.deletion_grace_days }} 天后**，你的账户、记录本备份、附件、收据和扫描件将被永久删除，你的登录账户也会被移除。我们灾难恢复备份中的副本将在之后的 {{ site.privacy.backup_expiry_days }} 天内过期。此操作无法撤销。
3. **你的订阅不会被自动取消。** 请先在 Google Play 或 App Store 中取消订阅（见上文）。

卸载 Motoor 只会删除手机上的副本。你的备份会一直保留，直到你删除账户。

如果你曾给我们发过邮件并希望删除这些往来邮件，请发送主题为“Delete my emails”（删除我的邮件）的邮件至 [{{ dev.email }}](mailto:{{ dev.email }}?subject=Delete%20my%20emails)。我们会在 30 天内删除，并通过电子邮件确认。

详情请参阅[隐私政策]({{ '/zh/privacy/' | relative_url }})。
