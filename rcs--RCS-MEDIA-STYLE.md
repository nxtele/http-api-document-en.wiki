# RCS Media Content Format Reference

This document describes the format requirements for common RCS message content objects, including text, media files, rich cards, carousel cards, and suggested actions.

> Note: Whether message content can be displayed completely on a device also depends on carrier capabilities, device model, operating system version, and client rendering capabilities.

## Message Type Overview

| Message Type     | Object Name  | Description                                                   |
| ---------------- | ------------ | ------------------------------------------------------------- |
| Text             | `Text`       | Plain text message content                                    |
| Media file       | `Media`      | Media resources, such as files, images, and videos            |
| Rich card        | `Card`       | A single rich card                                            |
| Carousel card    | `Carousel`   | A carousel of rich cards                                      |
| Suggested action | `Suggestion` | A user action such as opening a URL or dialing a phone number |

## Text Message `Text`

Supports text input.

| Type           | Requirement                                      |
| -------------- | ------------------------------------------------ |
| Content length | Maximum 2,500 characters                         |
| Encoding       | `UTF-8` or `US-ASCII`; `UTF-16` is not supported |

Example:

<img src="/images/apexcomm-text.png" alt="Text message example" style="width: 100%; max-width: 350px; height: auto;" />

## Media File `Media`

Supports sending media files through publicly accessible URLs.

| Type         | Requirement                                                                    |
| ------------ | ------------------------------------------------------------------------------ |
| File size    | Maximum 100 MB                                                                 |
| Resource URL | Must be publicly accessible                                                    |
| URL length   | Maximum 2,048 characters                                                       |
| File format  | `PDF`, `JPG`, `JPEG`, `GIF`, `H263`, `M4V`, `MP4`, `MPEG-4`, `MPEG`, or `WEBM` |

Example:

<img src="/images/file-message.png" alt="File message example" style="width: 100%; max-width: 350px; height: auto;" />

## Rich Card `Card`

Rich cards are suitable for displaying a single product, campaign, or service.

### Content Requirements

| Type         | Requirement                                                                   |
| ------------ | ----------------------------------------------------------------------------- |
| Title        | Maximum 200 characters                                                        |
| Description  | Maximum 2,000 characters                                                      |
| File size    | Maximum 100 MB                                                                |
| Resource URL | Must be publicly accessible                                                   |
| URL length   | Maximum 2,048 characters                                                      |
| File format  | `JPEG`, `JPG`, `GIF`, `PNG`, `H263`, `M4V`, `MP4`, `MPEG`, `MPEG4`, or `WEBM` |

### Image Layout

Android and iOS use different display rules, so image dimensions may render differently across devices. A standard vertical image-and-text layout is recommended.

| Layout Type                    | Aspect Ratio | Recommended Dimensions |
| ------------------------------ | ------------ | ---------------------- |
| Vertical image-and-text layout | 3:2          | 1620 × 1080            |

> Recommendation: To ensure important content is fully visible, reserve a 10%–15% safe margin around all edges of the image.

Example:

<img src="/images/card-message.png" alt="Rich card message example" style="width: 100%; max-width: 350px; height: auto;" />

## Carousel Card `Carousel`

Carousel cards are suitable for displaying multiple products, campaigns, or services at once.

### Content Requirements

| Type         | Requirement                                                                   |
| ------------ | ----------------------------------------------------------------------------- |
| Title        | Maximum 200 characters                                                        |
| Description  | Maximum 2,000 characters                                                      |
| File size    | Maximum 100 MB                                                                |
| Resource URL | Must be publicly accessible                                                   |
| URL length   | Maximum 2,048 characters                                                      |
| File format  | `JPEG`, `JPG`, `GIF`, `PNG`, `H263`, `M4V`, `MP4`, `MPEG`, `MPEG4`, or `WEBM` |

### Image Dimensions

| Type           | Aspect Ratio | Recommended Dimensions |
| -------------- | ------------ | ---------------------- |
| Carousel image | 16:9         | 1920 × 1080            |

> Recommendation: To ensure important content is fully visible, reserve a 10%–15% safe margin around all edges of the image.

Example:

<img src="/images/carousel-message.png" alt="Carousel card message example" style="width: 100%; max-width: 350px; height: auto;" />

## Suggested Action `Suggestion`

Suggested actions guide users to complete a specific action, such as opening a URL or dialing a phone number.

### Open a URL

When a message contains an “open URL” suggested action, the corresponding web page opens when the user taps it.

| Type         | Requirement                                                                                                  |
| ------------ | ------------------------------------------------------------------------------------------------------------ |
| URL protocol | Must start with `http://` or `https://`                                                                      |
| Note         | Avoid inaccessible URLs, faulty redirects, or incomplete protocols; these may cause message delivery to fail |

### Dial a Phone Number

When a message contains a “dial” suggested action, the user can tap it to call the specified number.

| Type          | Requirement                                                              |
| ------------- | ------------------------------------------------------------------------ |
| Number format | Standard E.164 format                                                    |
| Example       | `+8613888888888`                                                         |
| Note          | Do not include spaces, parentheses, hyphens, or other special characters |
