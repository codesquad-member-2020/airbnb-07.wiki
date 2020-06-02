## API 용어 설명 


| 용어 | 예시 |
| -------- | -------- | 
| 도시 종류  | Seattle, Boston, NewYork |



## 로그인 API 

<details markdown="1">
<summary>인터셉터 기능 구현 전 request에 넘어오는 사용자 이메일</summary>

- guswns1659@gmail.com
- 예시

```
GET http://15.164.35.235/api/mock/reservationInfo/guswns1659@gmail.com
```

</details>

<details markdown="1">
<summary>인터셉터 기능 구현 후 로그인 성공하면 예약 API 요청 시 헤더에 필요한 token 양식</summary>

```
{
"Authorization" : "fdsafdsafdsfdsafdshflwem"
}
```


</details>



## 숙박 데이터 요청 (init, filter)

<details markdown="1">
<summary>숙박 초기 데이터 요청(30개, "prices"도 포함)</summary>

- 요청 : 
    - Mock : GET http://15.164.35.235/api/mock/authorization/init
    - Real : GET http://15.164.35.235/api/init

- 응답

```
{
    "status": "200",
    "allData": [
        {
            "id": 1,
            "hotelName": "Stylish Queen Anne Apartment",
            "description": "Make your self at home in this charming one-bedroom apartment, centrally-located on the west side of Queen Anne hill.   This elegantly-decorated, completely private apartment (bottom unit of a duplex) has an open floor plan, bamboo floors, a fully equipped kitchen, a TV,  DVD player, basic cable, and a very cozy bedroom with a queen-size bed. The unit sleeps up to four (two in the bedroom and two on the very comfortable fold out couch, linens included) and includes free WiFi and laundry. The apartment opens onto a private deck, complete with it's own BBQ, overlooking a garden and a forest of black bamboo.    The Apartment is perfectly-located just one block from the bus lines where you can catch a bus and be downtown Seattle in fifteen minutes or historic Ballard in ten or a quick five-minute walk will bring you to Whole Foods and Peet's Coffee or take a fifteen minute walk to the top of Queen Anne Hill where you will find a variety of eclectic shops, bars, and restaurants. There is no",
            "location": "Seattle",
            "street": "Gilman Dr W, Seattle, WA 98119, United States",
            "latitude": "47.63628904",
            "longitude": "-122.3710252",
            "availableGuest": 4,
            "currentPrice": 81423,
            "previousPrice": 104635,
            "hotelRating": "3.7",
            "urls": [
                {
                    "id": 1,
                    "url": "https://a1.muscache.com/ac/pictures/67560560/cfe47d69_original.jpg?interpolation=lanczos-none&size=large_cover&output-format=jpg&output-quality=70"
                }
            ]
        },
        {
            "id": 2,
            "hotelName": "Bright & Airy Queen Anne Apartment",
            "description": "Chemically sensitive? We've removed the irritants triggering allergy or asthma attacks, like carpeting, forced air & used pillows, all culprits that harbor fungus, mold & bacteria.  No smoking, no pets.  Designed for healthy living, so breathe easy. Beautiful, hypoallergenic apartment in an extremely safe, quiet and pedestrian-friendly section of Queen Anne.  A leafy-green location that puts the best of Seattle at your doorstep. Free WiFi, free parking, ...even free pillows!  What's special about this place? Hypo-allergenic bedding, mattresses/covers and new pillows with each rental. (So feel free to take your new pillows with you!)  A beautiful restoration mixing period details & modern sensibilities: Hardwood floors throughout, white subway tile, low/no VOCs & non-toxic paints keep this home-away-from-home clean, smart and healthy. Radiant heat and oil radiators mean no blowing hot air or dust.  Great Amenities: Free WiFi & internet TV (LED flatscreen). Fully-equipped kitchen with st",
            "location": "Seattle",
            "street": "7th Avenue West, Seattle, WA 98119, United States",
            "latitude": "47.63912312",
            "longitude": "-122.3656665",
            "availableGuest": 4,
            "currentPrice": 161438,
            "previousPrice": 184650,
            "hotelRating": "3.7",
            "urls": [
                {
                    "id": 2,
                    "url": "https://a0.muscache.com/ac/pictures/14409893/f8e3ed8d_original.jpg?interpolation=lanczos-none&size=large_cover&output-format=jpg&output-quality=70"
                }
            ]
        },
        {
            "id": 3,
            "hotelName": "New Modern House-Amazing water view",
            "description": "New modern house built in 2013.  Spectacular sunset/water views and light, rooftop deck and lounge area, hot tub, 5 bedrooms, gourmet kitchen.  Perfect for 2-3 families, walk to downtown.  Located in highly desirable Queen Anne neighborhood. Our house is modern, light and fresh with a warm simple palette accented with barnwood, steel and concrete.  Open living spaces for entertaining, gourmet kitchen, deck off the kitchen, reading nook, half bath and smaller tv room off kitchen.  Fireplace with sofa and sitting area. Basement room is great for kids...this room has patio access and a garage door that opens into the space with basketball hoop right outside.  A queen bedroom and full bath are in the basement with concrete heated floors.  A queen sleeper sofa is in the tv area in the basement.  This room has a door if privacy is needed.  Great for a second family with kids.  The 2nd floor has 4 bedrooms (one queen in master, one twin bedroom, another bedroom has twin bunk beds and the last",
            "location": "Seattle",
            "street": "West Lee Street, Seattle, WA 98119, United States",
            "latitude": "47.62972413",
            "longitude": "-122.3694832",
            "availableGuest": 11,
            "currentPrice": 96195,
            "previousPrice": 119407,
            "hotelRating": "3.7",
            "urls": [
                {
                    "id": 3,
                    "url": "https://a2.muscache.com/ac/pictures/b4324e0f-a41b-4614-85a5-0e58c1983b99.jpg?interpolation=lanczos-none&size=large_cover&output-format=jpg&output-quality=70"
                }
            ]
        },
        {
            "id": 4,
            "hotelName": "Queen Anne Chateau",
            "description": "A charming apartment that sits atop Queen Anne hill, northwest facing bay windows with warm afternoon light setting over the Olympic Cascades. The space is perfect for one or two but can accommodate up to three on the fold-out memory foam cot.",
            "location": "Seattle",
            "street": "8th Avenue West, Seattle, WA 98119, United States",
            "latitude": "47.6384732",
            "longitude": "-122.3692791",
            "availableGuest": 3,
            "currentPrice": 99888,
            "previousPrice": 123100,
            "hotelRating": "3.7",
            "urls": [
                {
                    "id": 4,
                    "url": "https://a0.muscache.com/ac/pictures/94146944/6302c803_original.jpg?interpolation=lanczos-none&size=large_cover&output-format=jpg&output-quality=70"
                }
            ]
        },
        {
            "id": 5,
            "hotelName": "Charming craftsman 3 bdm house",
            "description": "Cozy family craftman house in beautiful neighborhood of Queen Anne, Seattle, Washinton. 3 bedrooms, can accomodate up to 6 people. 1,200 sq. feet space is your oasis. Perfect location! Cozy family craftman house in beautiful neighborhood of Queen Anne, Seattle, Washinton. 3 bedrooms, can accomodate up to 6 people. 1,200 sq. feet space is your oasis. Perfect location, walking distance to Whole Foods Market, a 7 minute drive from the Seattle Center (Space Needle, chihuly garden and glass, Children's Museum, Key Arena)! Across the street from golf course- 2 min walk! Relax, sun bath and watch the ferry boats go by on the large outdoor deck with a view of Elliot Bay!   Internet, cable TV with HBO, 3 bedrooms and 2 bathrooms each equipped with a bed for 2 (King, Queen, Queen). Washer and dryer in the unit. Fully stocked kitchen with high end All-Clad cookware. For your peace of mind, we have provided a first aid kit and an emergency kit equipped with water and food. We are always available ",
            "location": "Seattle",
            "street": "14th Ave W, Seattle, WA 98119, United States",
            "latitude": "47.6329184",
            "longitude": "-122.3724706",
            "availableGuest": 6,
            "currentPrice": 32183,
            "previousPrice": 55395,
            "hotelRating": "3.7",
            "urls": [
                {
                    "id": 5,
                    "url": "https://a1.muscache.com/ac/pictures/6120468/b0a55f2e_original.jpg?interpolation=lanczos-none&size=large_cover&output-format=jpg&output-quality=70"
                }
            ]
        },
        {
            "id": 6,
            "hotelName": "Private unit in a 1920s mansion",
            "description": "We're renting out a small private unit of one of Seattle's most beautiful houses to creative travelers.  The unit has it's own entrance to give you privacy in a cozy room with a new bed, great view/light, antiques and a newly remodeled bathroom. If you include a bit of your background in your housing request, you'll get a better chance to have it accepted.  If you're an artist or musician wanting some more space to create, let me know. As far as the physical space, the room and bathroom are separate from the rest of the house so you'll have as much privacy as you wish.  It doesn't have a TV but hopefully, you'll find more interesting things in Seattle to take your time. You'll get a passcode for the garage through which you get private and exclusive access to your unit. I work mostly from home and happy to give advice on ways to enjoy Seattle and it's surrounding areas.  If you let me know your schedule, I could see if we have overlap. This part of Queen Anne has wonderful views and qu",
            "location": "Seattle",
            "street": "West Comstock Street, Seattle, WA 98119, United States",
            "latitude": "47.63052548",
            "longitude": "-122.3661741",
            "availableGuest": 2,
            "currentPrice": 124508,
            "previousPrice": 147720,
            "hotelRating": "3.7",
            "urls": [
                {
                    "id": 6,
                    "url": "https://a2.muscache.com/ac/pictures/84791950/f83d59ea_original.jpg?interpolation=lanczos-none&size=large_cover&output-format=jpg&output-quality=70"
                }
            ]
        },
        {
            "id": 7,
            "hotelName": "Queen Anne Private Bed and Bath",
            "description": "Enjoy a quiet stay in our comfortable 1915 Craftsman bungalow in the West Queen Anne neighborhood. Street parking (free near entry), coffee, bakeries and neighborhood cafes nearby.  Close to Upper QA shopping district, Seattle Center and bus stops. Enjoy a quiet stay in our comfortable 1915 Craftsman bungalow in the West Queen Anne neighborhood. Street parking (free near entry), coffee, bakeries and neighborhood cafes nearby.  Close to Upper QA shopping district, Seattle Center and bus stops. Come and go as you wish through a separate entry with large foyer and covered exterior porch.  Parking on 10th Avenue West adjacent to entry is convenient and free. The room and bath are isolated from the rest of the house for your peace and privacy. The bedroom has a memory foam top double bed with comforter, pillows, large closet, dresser and desk /task light.   The bathroom has a pedestal sink and foot claw foot tub/shower. The large 5' tub is perfect for soaking your cares away.  We provide be",
            "location": "Seattle",
            "street": "10th Avenue West, Seattle, WA 98119, United States",
            "latitude": "47.63660545",
            "longitude": "-122.3685191",
            "availableGuest": 2,
            "currentPrice": 75268,
            "previousPrice": 98480,
            "hotelRating": "3.7",
            "urls": [
                {
                    "id": 7,
                    "url": "https://a2.muscache.com/ac/pictures/26505642/2c3a36d7_original.jpg?interpolation=lanczos-none&size=large_cover&output-format=jpg&output-quality=70"
                }
            ]
        },
        {
            "id": 8,
            "hotelName": "Tiny Garden cabin on Queen Anne",
            "description": "Our tiny cabin is private , very quiet and comfortable spot just for two. The bus is just across the street. Queen Anne ,Ballard and Downtown are a short bus ride. High Speed WI-FI. The bathroom is shared by our guests .  This cabin was built with Airbnb in mind, Queen bed with gel foam topper 110 heat with thermostat . Cherry hardwood floors . Oak bed frame and night stand . This cabin is very well insulated and is warm and quiet . The bathroom and shower is located in our house just a few steps away. There is plenty of street parking all around us. Bus line just a half block away. Just a ten minute bus ride to Pike Place Market. Private large back yard we have chickens that live there too. In the spring and summer the garden is a sight to see. If you want a private stay in a nice space this is it. Food within walking distance ,sculpture park is pretty close as well.  -What you get-  your own private space! use of a shared bathroom (for our guests) we have our own.  our back yard and ",
            "location": "Seattle",
            "street": "West Wheeler Street, Seattle, WA 98119, United States",
            "latitude": "47.64016054",
            "longitude": "-122.375856",
            "availableGuest": 2,
            "currentPrice": 50648,
            "previousPrice": 73860,
            "hotelRating": "3.7",
            "urls": [
                {
                    "id": 8,
                    "url": "https://a2.muscache.com/ac/pictures/83538305/d78f8dbd_original.jpg?interpolation=lanczos-none&size=large_cover&output-format=jpg&output-quality=70"
                }
            ]
        },
        {
            "id": 9,
            "hotelName": "Urban Charm || Downtown || Views",
            "description": "Nestled in the heart of the city, this space is turn of the century charm meets urban living; with gorgeous city views, nightlife, shopping, and restaurants within blocks.  Walking Score: 92 Located in the heart of the city, this space is turn of the century meets urban living, with off-street privacy and a yard. Full Apartment Garden area, patio and yard Laundry room I'm available as much or as little as you wish for the duration of your stay.  I'm happy to give you recommendations and insider tips on this great city! Walking Score: 92 4 blocks from Kerry Park Famous Seattle restaurants within 1 block The hill became a popular spot for the city's early economic and cultural elite to build their mansions, and the name derives from the architectural style typical of many of the early homes. According to Wikipedia, Queen Anne's demographic is power-singles, young unmarried professionals. It boasts a bustling main street with restaurants, bars, shopping, coffee shops, farmers market, Trad",
            "location": "Seattle",
            "street": "Queen Anne Avenue North, Seattle, WA 98109, United States",
            "latitude": "47.6324103",
            "longitude": "-122.3572161",
            "availableGuest": 2,
            "currentPrice": 87578,
            "previousPrice": 110790,
            "hotelRating": "3.7",
            "urls": [
                {
                    "id": 9,
                    "url": "https://a0.muscache.com/ac/pictures/85453284/d627f681_original.jpg?interpolation=lanczos-none&size=large_cover&output-format=jpg&output-quality=70"
                }
            ]
        },
        {
            "id": 10,
            "hotelName": "Airy + Bright Queen Anne Apartment",
            "description": "Beautiful apartment in an extremely safe, quiet and pedestrian-friendly section of Queen Anne.  A leafy-green location that puts the best of Seattle at your doorstep. Free WiFi, free parking, ...even free pillows!*  What's special about this place? A beautiful restoration mixing period details & modern sensibilities: Hardwood floors throughout, white subway tile, low/no VOCs & non-toxic paints keep this home-away-from-home clean, smart and healthy. Radiant heat and oil radiators mean no blowing hot air or dust.  Hypo-allergenic bedding, mattresses/covers and new pillows with each rental. (That's right, they're yours to keep, so feel free to take your new pillows with you.  More on this, below...)  Great Amenities: Free WiFi & internet TV (LED flatscreen). Fully-equipped kitchen with stainless-steel appliances, sink & disposal. Large washer & dryer.  Iron/ironing board. Hairdryer. Plenty of storage. Convenient parking, both on- and off-street. The Best Location: Enjoy Seattle's celebrat",
            "location": "Seattle",
            "street": "7th Avenue West, Seattle, WA 98119, United States",
            "latitude": "47.63749172",
            "longitude": "-122.3668886",
            "availableGuest": 4,
            "currentPrice": 161438,
            "previousPrice": 184650,
            "hotelRating": "3.7",
            "urls": [
                {
                    "id": 10,
                    "url": "https://a2.muscache.com/ac/pictures/33003258/f5cb2139_original.jpg?interpolation=lanczos-none&size=large_cover&output-format=jpg&output-quality=70"
                }
            ]
        }
    ],
    "prices":[
      {
         "total":10,
         "price":10000
      },
      {
         "total": 10,
         "price": 20000
      }
   ]
}
```

</details>

<details markdown="1">
<summary>필터링된 데이터</summary>

- 요청 : 
    - Mock : POST http://15.164.35.235/api/mock/authorization/filter
    - Real : POST http://15.164.35.235/api/filter
    - 요청바디 
```
{
   "location" : "Seattle",
   "startDate":"2020-05-28",
   "endDate":"2020-05-30",
   "people":5,
   "min":100000 or null,
   "max" : 200000 or null
}
```


- 응답

```
{
   "status":"200",
   "allData":[
      {
         "id":3,
         "hotelName":"New Modern House-Amazing water view",
         "description":"New modern house built in 2013.  Spectacular sunset/water views and light, rooftop deck and lounge area, hot tub, 5 bedrooms, gourmet kitchen.  Perfect for 2-3 families, walk to downtown.  Located in highly desirable Queen Anne neighborhood. Our house is modern, light and fresh with a warm simple palette accented with barnwood, steel and concrete.  Open living spaces for entertaining, gourmet kitchen, deck off the kitchen, reading nook, half bath and smaller tv room off kitchen.  Fireplace with sofa and sitting area. Basement room is great for kids...this room has patio access and a garage door that opens into the space with basketball hoop right outside.  A queen bedroom and full bath are in the basement with concrete heated floors.  A queen sleeper sofa is in the tv area in the basement.  This room has a door if privacy is needed.  Great for a second family with kids.  The 2nd floor has 4 bedrooms (one queen in master, one twin bedroom, another bedroom has twin bunk beds and the last",
         "location":"Seattle",
         "street":"West Lee Street, Seattle, WA 98119, United States",
         "latitude":"47.62972413",
         "longitude":"-122.3694832",
         "availableGuest":11,
         "currentPrice":96195,
         "previousPrice":119407,
         "hotelRating":"3.7",
         "urls":[
            {
               "id":3,
               "url":"https://a2.muscache.com/ac/pictures/b4324e0f-a41b-4614-85a5-0e58c1983b99.jpg?interpolation=lanczos-none&size=large_cover&output-format=jpg&output-quality=70"
            }
         ]
      },
      {
         "id":5,
         "hotelName":"Charming craftsman 3 bdm house",
         "description":"Cozy family craftman house in beautiful neighborhood of Queen Anne, Seattle, Washinton. 3 bedrooms, can accomodate up to 6 people. 1,200 sq. feet space is your oasis. Perfect location! Cozy family craftman house in beautiful neighborhood of Queen Anne, Seattle, Washinton. 3 bedrooms, can accomodate up to 6 people. 1,200 sq. feet space is your oasis. Perfect location, walking distance to Whole Foods Market, a 7 minute drive from the Seattle Center (Space Needle, chihuly garden and glass, Children's Museum, Key Arena)! Across the street from golf course- 2 min walk! Relax, sun bath and watch the ferry boats go by on the large outdoor deck with a view of Elliot Bay!   Internet, cable TV with HBO, 3 bedrooms and 2 bathrooms each equipped with a bed for 2 (King, Queen, Queen). Washer and dryer in the unit. Fully stocked kitchen with high end All-Clad cookware. For your peace of mind, we have provided a first aid kit and an emergency kit equipped with water and food. We are always available ",
         "location":"Seattle",
         "street":"14th Ave W, Seattle, WA 98119, United States",
         "latitude":"47.6329184",
         "longitude":"-122.3724706",
         "availableGuest":6,
         "currentPrice":32183,
         "previousPrice":55395,
         "hotelRating":"3.7",
         "urls":[
            {
               "id":5,
               "url":"https://a1.muscache.com/ac/pictures/6120468/b0a55f2e_original.jpg?interpolation=lanczos-none&size=large_cover&output-format=jpg&output-quality=70"
            }
         ]
      }
   ]
}
```

</details>

## 예약 관련 API


<details markdown="1">
<summary>예약 하기</summary>

- 요청 : 
    - Mock : POST http://15.164.35.235/api/mock/authorization/{accommodationId}/guswns1659@gmail.com
    - Real : POST http://15.164.35.235/api/authorization/{accommodationId}
    - 요청바디 
```
{
   "startDate":"2020-03-05",
   "endDate":"2020-03-10",
   "people":5,
   "totalPrice":100000
}
```

- 예약 성공 응답데이터
```
{
   "status": "202",
   "message":"예약에 성공했습니다."
}
```

- 예약 성공 응답데이터
```
{
   "status": "202",
   "message":"예약에 실패했습니다." or "해당 날짜엔 이미 예약이 있습니다."
}
``` 


</details>


<details markdown="1">
<summary>예약 정보 조회</summary>

- 요청 : 
    - Mock : GET http://15.164.35.235/api/mock/authorization/reservationInfo/guswns1659@gmail.com
    - Real : GET http://15.164.35.235/api/authorization/reservationInfo
- 응답 : 

```
{
    "status": "200",
    "allData": [
        {
            "accommodationId": 2,
            "hotelName": "Bright & Airy Queen Anne Apartment",
            "urls": [
                {
                    "id": 2,
                    "url": "https://a0.muscache.com/ac/pictures/14409893/f8e3ed8d_original.jpg?interpolation=lanczos-none&size=large_cover&output-format=jpg&output-quality=70"
                }
            ],
            "reservation": {
                "id": 2,
                "startDate": "2020-06-01",
                "endDate": "2020-06-03",
                "people": 5,
                "totalPrice": 100000
            }
        },
        {
            "accommodationId": 1,
            "hotelName": "Stylish Queen Anne Apartment",
            "urls": [
                {
                    "id": 1,
                    "url": "https://a1.muscache.com/ac/pictures/67560560/cfe47d69_original.jpg?interpolation=lanczos-none&size=large_cover&output-format=jpg&output-quality=70"
                }
            ],
            "reservation": {
                "id": 3,
                "startDate": "2020-06-01",
                "endDate": "2020-06-03",
                "people": 5,
                "totalPrice": 100000
            }
        }
    ]
}
```


</details>

<details markdown="1">
<summary>예약 취소 요청</summary>

- 요청 : 
    - Mock : DELETE http://15.164.35.235/api/mock/authorization/{accommodationId}/{reservationId}/guswns1659@gmail.com
    - Real : DELETE http://15.164.35.235/api/authorization/{accommodationId}/{reservationId}

- 응답 : 

```
{
   "status":"200" or "202",
   "message":"예약 취소에 성공했습니다."
}
```
</details>

