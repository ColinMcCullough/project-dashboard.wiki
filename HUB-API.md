_Original Documentation Created by Will "Don't Start Nothin, Won't Be Nothin" Sharp_

## In this article:

  * [Authentication](#security-and-authentication)
  * [Create Client](#create-client)
  * [Create Location](#create-location)
  * [Update Location](#update-location)

***

## Security and authentication
### OAuth access token
The Hub API supports OAuth authorization flows.

In your requests, specify the access token in an Authorization header as follows:

Authorization: Bearer {access_token}

Example:

Authorization: Bearer gErypPlm4dOVgGRvA1ZzMH5MQ3nLo8bo

If you use curl to test different endpoints, you can use the following format:

    curl https://obscura.zendesk.com/api/v2/users.json \
      -H "Authorization: Bearer gErypPlm4dOVgGRvA1ZzMH5MQ3nLo8bo"

If you use Postman to test different endpoints, you can use the following format:

![Postman Configuration](https://g5-assets-cld-res.cloudinary.com/image/upload/q_auto,f_auto,fl_lossy/v1606857465/g5/g5-c-5m7dbzm9x-willy-storage-corp/g5-cl-1k61yl6qu4-hollywood-storage/uploads/postman-auth_sdi9ml.png)


***

## Create Client
### Create Client Fields

`POST ￼/api/v4/client￼`

Client fields that can be created are:
| Field | Required? | Type | Validation |
| --- | --- | --- | --- |
| `name` | yes | string | none |
| `branded_name` | yes | string | none |
| `state` | yes | string | valid two letter state |
| `city` | yes | string | none |
| `country` | yes | string | One of "US", "CA" |
| `domain_type` | yes | string | "SingleDomainClient" or "MultiDomainClient" |
| `naked_domain` | yes* | string | valid domain format, not already taken |
| `vertical` | yes | string | One of "Self-Storage", "Apartments", "Senior-Living", "Veterinarian" |

### Notes:
* `status` will be set to "Onboarding" when creating a client
* `secure_domain` will be set to TRUE when creating a client
* `naked_domain` only required if domain type is set to "SingleDomainClient"

### Example Request Body
    {
      "client": {
        "name": "Company 1",
        "branded_name": "Branded Company",
        "state": "CA",
        "city": "Los Angeles",
        "country": "US",
        "domain_type": "MultiDomainClient",
        "vertical": "Self-Storage",
        "naked_domain": "test.com"
      }
    }

### Example Response
    {
        "id": 1679,
        "client_urn": "g5-c-5oyyx0mnj-company-five"
    }


***

## Create Location
### Create Location Fields

`POST ￼/api/v4/clients/:client_urn/locations￼`

Location fields that can be created are:
| Field | Required? | Type | Validation |
| --- | --- | --- | --- |
| `name` | yes | string | unique to client |
| `street_address_1` | yes | string | none |
| `street_address_2` | no | string | none |
| `city` | yes | string | none |
| `state` | yes | string | valid two letter state* |
| `postal_code` | yes | string | none |
| `display_phone_number` | yes | string | valid phone number format |
| `naked_domain` | yes* | string | valid domain format, not already taken |

### Notes:
* `status` will be set to "Pending" when creating a location
* `naked_domain` only required if domain type for client is set to "MultiDomainClient"
* There is currently no way to designate a different country than that of the location's client. The only states that will be accepted are ones from the client's country

### Example Request Body
    {
      "location": {
        "name": "Location 1",
        "street_address_1": "482 Botsford Fall",
        "street_address_2": "Addr 2",
        "city": "Portland",
        "state": "OR",
        "postal_code": "70523-4037",
        "display_phone_number": "619-888-3333",
        "naked_domain": "lehnerhalvorson766.com"
      }
    }

### Example Response
    {
        "id": 21529,
        "location_urn": "g5-cl-1kxqo5c1h5-oregon-authority-pendelton-or"
    }


***

## Update Location
### Update Location Fields

`PUT ￼/api/v4/clients/:client_urn/locations/:urn￼`

Location fields that can be updated are:
| Field | Required? | Type | Validation |
| --- | --- | --- | --- |
| `name` | no | string | none |
| `internal_branded_name` | no | string | none |
| `email` | no | string | valid email format |
| `status` | no | string | One of "Pending", "Live", "Suspended", "Deleted" |
| `corporate` | no | boolean | none |
| `off_platform` | no | boolean | if true, `off_platform_link` can't be blank |
| `off_platform_link` | no | string | none |
| `service_1` | no | string | none |
| `service_2` | no | string | none |
| `service_3` | no | string | none |
| `service_4` | no | string | none |
| `service_5` | no | string | none |
| `naked_domain`* | no | string | valid domain format, not already taken |
| `street_address_1` | no | string | none |
| `street_address_2` | no | string | none |
| `city` | no | string | none |
| `state` | no | string | valid two letter state, must exist in the location's country |
| `postal_code` | no | string | none |
| `country` | no | string | One of "US", "CA"* |
| `neighborhood` | no | string | none |
| `neighborhood_2` | no | string | none |
| `display_phone_number` | no | string | valid phone number format |
| `local_phone_number` | no | string | valid non-toll-free format |
| `fax` | no | string | none |
| `twitter_username` | no | string | none |
| `yelp_username` | no | string | none |
| `youtube_username` | no | string | none |
| `facebook_username` | no | string | none |
| `linkedin_username` | no | string | none |
| `instagram_username` | no | string | none |
| `tumblr_username` | no | string | none |
| `vimeo_username` | no | string | none |
| `pinterest_username` | no | string | none |
| `foursquare_username` | no | string | none |
| `business_description` | no | string | Text length must be between 250 and 750 characters |
| `business_open_date` | no | string |  valid date format (i.e. "February 10, 2020", "2020-01-01", "06/06/2020")  |
| `business_owner_name` | no | string | none |
| `business_email` | no | string | valid email format |
| `license_number` | no | string | none |
| `payment_type` | no | JSON | valid JSON format (see example below), "1" or "0" for true or false |
| `appointment_url` | no | string | valid domain format |
| `override_listing_phone` | no | boolean |  if true, `listing_phone` can't be blank  |
| `listing_phone` | no | string | only updatable if `override_listing_phone` is set to true, valid phone number format |
| `override_listing_phone_note` | no | string | required if `override_listing_phone` is set to true  |

The following fields vary depending on the client's vertical listed in the vertical column (the veterinarian vertical doesn't use any of the following fields):
| Field | Required? | Type | Vertical | Validation |
| --- | --- | --- | --- | --- |
| `property_feature_1` | no | string | SS | none |
| `property_feature_2` | no | string | SS | none |
| `property_feature_3` | no | string | SS | none |
| `property_feature_4` | no | string | SS | none |
| `property_feature_1` | no | string | MF | One of 'Luxury", "Affordable", "Modern", "Gated", "Furnished", "Garden Style", "High Rise", "New", "Upgraded", "Townhome Style", "Smart", "Upscale"  |
| `property_feature_2` | no | string | MF | One of 'Luxury", "Affordable", "Modern", "Gated", "Furnished", "Garden Style", "High Rise", "New", "Upgraded", "Townhome Style", "Smart", "Upscale" |
| `property_feature_3` | no | string | MF | One of 'Luxury", "Affordable", "Modern", "Gated", "Furnished", "Garden Style", "High Rise", "New", "Upgraded", "Townhome Style", "Smart", "Upscale" |
| `property_feature_4` | no | string | MF | One of 'Luxury", "Affordable", "Modern", "Gated", "Furnished", "Garden Style", "High Rise", "New", "Upgraded", "Townhome Style", "Smart", "Upscale" |
| `landmark_1_name` | no | string | SS, MF, SL | none |
| `landmark_1_type` | no | string | SS, MF, SL | One of "Hospital", "Lake", "Recreation Area", "Military Base", "Employer", "University" |
| `landmark_2_name` | no | string | SS, MF, SL | none |
| `landmark_2_type` | no | string | SS, MF, SL |  One of "Hospital", "Lake", "Recreation Area", "Military Base", "Employer", "University" |
| `landmark_3_name` | no | string | SS, MF, SL | none |
| `landmark_3_type` | no | string | SS, MF, SL |  One of "Hospital", "Lake", "Recreation Area", "Military Base", "Employer", "University" |
| `nearby_roadway_1` | no | string | SS, MF, SL* | none |
| `nearby_roadway_2` | no | string | SS | none |
| `nearby_healthcare_1` | no | string | SL | none |
| `nearby_gasoline` | no | string | SS | none |
| `pay_online_url` | no | string | SS, MF, SL | none |
| `nearby_employers` | no | string | MF | none |
| `nearby_employer_1` | no | string | MF | none |
| `nearby_employer_2` | no | string | MF | none |
| `nearby_employer_3` | no | string | MF | none |
| `nearby_schools` | no | string | MF | none |
| `nearby_school_1` | no | string | MF | none |
| `nearby_school_2` | no | string | MF | none |
| `nearby_restaurants` | no | string | MF | none |
| `nearby_shopping` | no | string | MF | none |
| `apartment_amenity_1` | no | string | MF | none |
| `apartment_amenity_2` | no | string | MF | none |
| `apartment_amenity_3` | no | string | MF | none |
| `community_amenity_1` | no | string | MF, SL | none |
| `community_amenity_2` | no | string | MF, SL | none |
| `community_amenity_3` | no | string | MF, SL | none |
| `community_service_1` | no | string | SL | none |
| `community_service_2` | no | string | SL | none |

### Notes:
* `named_domain` is only editable if the location belongs to a MultiDomain client
* If you are updating the `country` you will also need to update the `state` at the same time since it will no longer be a valid state after `country` is updated
* only one 'nearby roadway' is allowed in MF and SL locations

### Example Request Body
    {
      "location": {
        "name": "Location 1",
        "street_address_1": "482 Botsford Fall",
        "street_address_2": "Addr 2",
        "city": "Portland",
        "state": "OR",
        "postal_code": "70523-4037",
        "corporate": true,
        "payment_type": {
            "american_express":"1", 
            "cash": "1", 
            "check": "1", 
            "discover": "0", 
            "mastercard": "0", 
            "visa": "0"
        }
      }
    }

### Example Response
    {
        "id": 21529,
        "location_urn": "g5-cl-1kxqo5c1h5-oregon-authority-pendelton-or"
    }
