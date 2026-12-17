---
title: HTTP2 delivery of content
description: Learn about how HTTP/2 improves the way browsers and servers communicate, allowing for faster transfer of information while reducing the amount of needed processing power.
contentOwner: Rick Brough
products: SG_EXPERIENCEMANAGER/6.5/ASSETS
topic-tags: dynamic-media
content-type: reference
role: User, Admin
feature: Publishing,Configuration
solution: Experience Manager, Experience Manager Assets
exl-id: 7576e0e3-b05a-483b-9d38-316ddf0d5816
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
  - id: d09181b5-a36a-43de-ba01-36641440bc43
    internal-label: Experience Manager Assets
feature_v2:
  - id: da0dfbce-df02-4f8b-b32d-a4e3b1d05085
    internal-label: Configuration
  - id: f59890ff-de81-47d5-9ef8-7ab2dd10c6c3
    internal-label: Authoring and publishing content
subfeature_v2:
  - id: f901afa4-5613-4581-add5-219fa5f03fb5
    internal-label: Publishing
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
---
# HTTP/2 delivery of content {#http-delivery-of-content}

Adobe is excited to announce the availability of HTTP/2 delivery of content with the overall benefit of improved performance.

>[!NOTE]
>
>This feature requires that you use the standard CDN that is bundled with Adobe Experience Manager Dynamic Media. Any other custom CDN is not supported with this feature.

## What is HTTP/2? {#what-is-http}

HTTP/2 improves the way browsers and servers communicate. It allows for faster transfer of information while reducing the amount of processing power that is needed.

The following website describes HTTP/2 and its benefits in a brief and simple manner:

[What you must know about HTTP/2](https://www.engadget.com/2015-02-24-what-you-need-to-know-about-http-2.html)

## What are the key benefits of moving to HTTP/2 for content delivery? {#what-are-the-key-benefits-of-moving-to-http-for-content-delivery}

Performance improvement can vary widely. It is based on factors such as your website's code, Dynamic Media usage, and the consumer's device, screen, and location.

Adobe's own testing yielded the following results:

* For images, response time improved 7%–28% depending on device and browser. The most notable performance gains were on iOS devices.
* For viewers, load time performance improved by up to 15%.

See also [An Introduction to HTTP/2](https://techdocs.akamai.com/tutorials/docs/introducing-http-2)

## Am I eligible to switch over to HTTP/2? {#am-i-eligible-to-switch-over-to-http}

To use HTTP/2, you must meet the following requirements:

* Use secure HTTPS for your rich media requests.
* Use the Adobe-bundled CDN (content delivery network) as part of your Dynamic Media license.
* Use a dedicated (non-company-h.assetsadobe#.com) domain.

  If you already have a dedicated domain, you can request to activate this feature through Adobe Customer Support.

  If you do not have a dedicated domain, Adobe plans to schedule your transition to HTTP/2 in 2018.

## What is the process for enabling HTTP/2 for my Dynamic Media account? {#what-is-the-process-for-enabling-http-for-my-dynamic-media-account}

You initiate the request to enable HTTP/2; it is not performed automatically.

1. To enable HTTP/2, initiate an Adobe Customer Support request. See [Open a support ticket](https://experienceleague.adobe.com/?support-solution=General&lang=en&support-tab=home#support).

    1. Provide the following information in your support request:

        1. Primary contact name, email, phone.
        1. All domains to be transitioned to HTTP/2.
        1. Verify you use secure HTTPS for rich media requests.
        1. Verify you use the CDN through Adobe and that you do not have a direct relationship with the CDN provider.
        1. Verify you use a dedicated domain. If you use Dynamic Media, you must use a dedicated domain.

    1. Customer Support adds you to the HTTP/2 customer waitlist in the order requests were received.
    1. When Adobe is ready to handle your request, Customer Support contacts you to coordinate the transition and set a target date.
    1. You are notified after completion and can verify successful transition to HTTP/2.

       Because the browser does not provide this information, it is necessary to download an extension.

       For Firefox and Chrome, there is an extension called "HTTP/2 and SPDY Indicator." Browsers only support HTTP/2 securely, so it is necessary to call a URL with https to verify. If HTTP/2 is supported, the extension indicates it with a blue Flash symbol and a header "X-Firefox-Spdy": "h2."

## When can I expect to be transitioned to HTTP/2? {#when-can-i-expect-to-be-transitioned-over-to-http}

Requests are processed in the order Customer Support receives them.

>[!NOTE]
>
>There can be a significant delay because the transition to HTTP/2 involves clearing the cache. Therefore, only a few customer transitions can be handled at a time.

## What are the risks with moving to HTTP/2? {#what-are-the-risks-with-moving-to-http}

The transition to HTTP/2 clears your cache at the CDN because it involves moving to a new CDN configuration.

The non-cached content directly hits Adobe's origin servers until the cache is rebuilt again. As such, Adobe plans to handle a few customer transitions at a time so that acceptable performance is maintained when pulling requests from the origin.

## How can you verify whether a URL or website is activated with HTTP/2? {#how-can-you-verify-whether-a-url-or-website-is-activated-with-http}

Because the browser does not state this fact, it is necessary to download an extension.

For Firefox and Chrome, there is an extension called "HTTP/2 and SPDY Indicator." Browsers only support http/2 securely, so it is necessary to call a URL with https to verify. If http/2 is supported, the extension indicates it with a blue Flash symbol and a header `X-Firefox-Spdy`: `h2`.
