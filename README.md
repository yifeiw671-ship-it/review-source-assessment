# review-source-assessment
# Amazon Review Source Assessment

## Goal

Assess whether Amazon can serve as a source of full customer reviews that
can be accessed repeatedly over time.

## Method

I opened six Amazon product pages in Chrome Incognito while signed out.
I recorded the information visible in each product page's Customer
reviews section and checked for a sign-in prompt.

## Initial observations

| Product | Visible while signed out | Access to full individual reviews |
|---|---|---|
| [TALIX H30 Bluetooth Headphones](https://www.amazon.com/dp/B0GKG1S8BS) | 4.6/5, 469 global ratings, and an AI-generated summary | Sign-in prompt displayed. No individual reviews visible. |
| [RORSOU B8 Bluetooth Headphones](https://www.amazon.com/dp/B0DPQFNNHY) | 4.5/5, 2,096 global ratings, an AI-generated summary, and four short excerpts under “Sound quality” | Sign-in prompt displayed. Only excerpts were visible in the topic panel. |
| [Apple AirPods Pro 3](https://www.amazon.com/dp/B0FQFB8FMG) | 4.4/5, 18,365 global ratings, a star-rating breakdown, and an AI-generated summary | Sign-in prompt displayed. No individual reviews visible. |
| [Amazon Echo Dot](https://www.amazon.com/dp/B0FXN2JWST) | 4.1/5, 81 global ratings, a star-rating breakdown, an AI-generated summary, and three topic links | Sign-in prompt displayed. No individual reviews visible. |
| [Nutribullet Turbo Tumbler Personal Blender (NB30400SG)](https://www.amazon.com/dp/B0H85G74MP) | 4.4/5, 221 global ratings, a star-rating breakdown, an AI-generated summary, and four short excerpts under “Performance” | Sign-in prompt displayed. Clicking “Read more” required signing in to view the full review. |
| [BowFlex Results Series 552 SelectTech Adjustable Dumbbells](https://www.amazon.com/dp/B0FRNG2N5H) | 4.7/5, 415 global ratings, a star-rating breakdown, an AI-generated summary, and four short excerpts under “Quality” | Sign-in prompt displayed. Clicking “Read more” required signing in to view the full review. |

## Follow-up

**Product 1 Dec. 4, 2026, 11:26 a.m. ET — TALIX H30 (Product 1)**
I revisited the product page in Chrome Incognito while signed out.
The overall rating remained 4.6 out of 5, and the global rating count
increased from 469 to 491. Selecting “Sound quality” displayed four
short review excerpts from clicking "read more". The page still prompted 
me to sign in to seecustomer reviews. No full individual reviews were 
visible on the product page.

**Product 2 Dec. 2, 2026, 6:38 p.m. ET — RORSOU B8**
I revisited the product page in Chrome Incognito while signed out.
Short excerpts were still visible under “Sound quality.” Clicking
“Read more” redirected me to Amazon’s sign-in page. I could not read
the full review while signed out.

**Product 3 Dec. 4, 2026, 11:30 a.m. ET — Apple AirPods Pro 3**
I revisited the product page in Chrome Incognito while signed out.
The overall rating remained 4.4 out of 5, and the global rating count
increased from 18,365 to 18,787. Selecting “Sound quality” displayed
four short review excerpts from clicking "read more". The page still 
prompted me to sign in to see customer reviews.

**Product 4 Dec. 4, 2026, 11:33 a.m. ET — Amazon Echo Dot**
I revisited the product page in Chrome Incognito while signed out.
The overall rating increased from 4.1 to 4.3 out of 5, and the number
of global ratings increased from 81 to 121. Selecting “Sound quality”
displayed four short review excerpts from clicking "read more". The page
still prompted me to sign in to see customer reviews.



## App Store Feasibility

### Google Play — Duolingo: Learn Languages

**Test date:** December 16, 2026  
**Storefront:** United States  
**Access:** Chrome Incognito, signed out

#### Method

I opened the Duolingo listing, selected the “Phone” view, and opened “See all reviews.” I kept the “Most relevant” sort order and scrolled
through the review window without signing in.

#### Observed results

- **Listing summary:** Google Play displayed an overall rating of 4.7/5 and labeled the listing with 49.9M reviews.
- **Manual sample:** I checked six distinct reviews. Review text, individual star ratings, calendar dates, and helpful-vote counts
  were visible for all six.
- **Content:** The reviews described specific experiences with lesson design, free-tier limits, ads, notifications, and app bugs.
- **Fields not visible:** The review window did not show a time of day or a review ID for the sampled reviews.

#### Programmatic retrieval

Pending. This check established what was visible in the browser.
Programmatic retrieval and repeatability have yet to be tested.

[Duolingo on Google Play](https://play.google.com/store/apps/details?id=com.duolingo&hl=en-US&gl=US)

### Apple App Store — Duolingo: Learn Languages

**Test date:** December 16, 2026  
**Storefront:** United States  
**Access:** Chrome Incognito, signed out

#### Method

I opened Duolingo’s “Ratings & Reviews” page in the iPhone storefront and clicked “more” on individual user reviews. The links I tested opened
the full review in a pop-up without requiring sign-in.

#### Observed results

- **Listing summary:** The App Store displayed an overall rating of 4.7/5 and labeled the listing with 5.7M ratings.
- **Manual sample:** The user reviews I inspected showed a title, review text, an individual star rating, a date, and the reviewer’s
  display name. The dates shown included the month and day.
- **Content:** The reviews described language-learning progress, ads, limits on free lessons, and requests for separate user profiles.
- **Fields not visible:** The reviews I inspected did not display the year, time of day, or a review ID.

#### Programmatic retrieval

Pending. This check confirmed that the reviews tested could be expanded while signed out. 
Programmatic retrieval and repeatability have yet to be tested.

[Duolingo on the Apple App Store](https://apps.apple.com/us/app/duolingo-learn-languages/id570060128?see-all=reviews&platform=iphone)


### Google Play — Spotify: Music and Podcasts

**Test date:** December 16, 2026  
**Storefront:** United States  
**Access:** Chrome Incognito, signed out

#### Method

I opened the Spotify listing, selected the “Phone” view, and opened the ratings and reviews window without signing in. The page displayed
a Chinese-language interface during this check.

#### Observed results

- **Listing summary:** Google Play displayed an overall rating of 4.3/5 and approximately 34.57 million reviews.
- **Manual sample:** I checked three distinct reviews across the listing and the review window. Review text, individual star ratings, full
  calendar dates, reviewer display names, and helpful-vote counts were visible for all three.
- **Content:** The reviews raised concerns about privacy, missing tracks, ads, and restrictions on skipping songs without Premium.
- **Fields not visible:** No time of day or review ID was visible in the views I inspected.

#### Programmatic retrieval

Pending. Programmatic retrieval and repeatability have yet to be tested.

[Spotify on Google Play](https://play.google.com/store/apps/details?gl=US&id=com.spotify.music)

### Apple App Store — Spotify: Music and Podcasts

**Test date:** December 16, 2026  
**Storefront:** United States  
**Access:** Chrome Incognito, signed out

#### Method

I opened Spotify’s “Ratings & Reviews” page in the iPhone storefront.
I clicked “more” on an individual user review, and the full text opened in a pop-up without requiring sign-in.

#### Observed results

- **Listing summary:** The App Store displayed an overall rating of 4.8/5 and 44 million ratings.
- **Manual sample:** The review cards showed titles, text previews, individual star ratings, and reviewer display names. The page showed
  a mix of month-and-day dates and relative dates such as “4d ago.” Developer responses were also visible on some cards.
- **Content:** The feedback covered playback interruptions, offline listening, ads, and changes to the iPad interface. One review gave
  five stars while criticizing the interface.
- **Fields not visible:** No year, time of day, or review ID was visible in the review cards or the expanded review I checked.

#### Programmatic retrieval

Pending. Programmatic retrieval and repeatability have yet to be tested.

[Spotify on the Apple App Store](https://apps.apple.com/us/app/spotify-music-and-podcasts/id324684580?platform=iphone&see-all=reviews)


### Google Play — Airbnb

**Test date:** December 16, 2026  
**Storefront:** United States  
**Access:** Chrome Incognito, signed out

#### Method

I opened the Airbnb listing and viewed the “Phone” reviews in the ratings and reviews window. The page used a Chinese-language interface,
and the review window showed “Most relevant” as the selected sort order.

#### Observed results

- **Listing summary:** Google Play displayed an overall rating of 4.5/5 and approximately 1.95 million reviews.
- **Manual sample:** I checked three distinct reviews. All three displayed review text, individual star ratings, full calendar dates,
  and reviewer display names. A helpful-vote count was visible on one of the three.
- **Content:** The reviews discussed host messaging, map integration, the ease of using the app, and customer support.
- **Fields not visible:** No time of day or review ID was visible in the review window.

#### Programmatic retrieval

Pending. Programmatic retrieval and repeatability have yet to be tested.

[Airbnb on Google Play](https://play.google.com/store/apps/details?gl=US&id=com.airbnb.android)

### Apple App Store — Airbnb

**Test date:** December 16, 2026  
**Storefront:** United States  
**Access:** Chrome Incognito, signed out

#### Method

I opened Airbnb’s “Ratings & Reviews” page in the iPhone storefront.
I clicked “more” on one user review and could read its full text in a pop-up without signing in.

#### Observed results

- **Listing summary:** The App Store displayed an overall rating of 4.8/5 and approximately 704,000 ratings.
- **Manual sample:** The review cards showed titles, review text, individual star ratings, and reviewer display names. Visible dates
  showed the month and day. The expanded review displayed the same fields alongside its full text.
- **Content:** The reviews discussed booking features, account access, customer support, and experiences with hosts and stays.
- **Fields not visible:** No year, time of day, or review ID was visible in the expanded review I checked.

#### Programmatic retrieval

Pending. Programmatic retrieval and repeatability have yet to be tested.

[Airbnb on the Apple App Store](https://apps.apple.com/us/app/airbnb/id401626263?see-all=reviews&platform=iphone)

### Summary of Manual Store Checks

I checked Duolingo, Spotify, and Airbnb across Google Play and the
Apple App Store in Chrome Incognito while signed out. Both stores
displayed individual review text, star ratings, and date information.
On the Apple App Store, the “more” links I tested opened the full review
without requiring sign-in. Exact timestamps and review IDs were not
visible in the browser views I inspected.

The next step is to identify a retrieval method that fits each store’s
usage conditions. For any suitable method, I will retrieve a small
sample, record which fields are returned, and repeat the test using
the same settings. Those results will inform the recommendation for
the next phase.


