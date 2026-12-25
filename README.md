# n-erp: Purchase Order API

A practice Mule 4 project by [Mule Wave Technology](https://mulewave.com/). RAML first, APIkit router, DataWeave and Object Store. All data is made up.

![n-erp in Anypoint Studio](screenshots/studio-overview.png)

## Requirements

- Anypoint Studio 7 with Mule runtime 4.8.6
- Java 17

## Run

1. Clone this repository and import it in Studio: **File > Import > Anypoint Studio > Anypoint Studio project from File System**.
2. Right-click the project and choose **Run As > Mule Application**. Wait for `DEPLOYED`.
3. API: `http://localhost:8081/api`. API Console: `http://localhost:8081/console/`.

## Endpoints

| Method | Path | Success |
|---|---|---|
| POST | `/purchase-orders` | 201 |
| GET | `/purchase-orders?status=APPROVED` | 200 |
| GET | `/purchase-orders/{poId}` (JSON, or XML with `Accept: application/xml`) | 200 |
| PUT | `/purchase-orders/{poId}` | 200 |
| DELETE | `/purchase-orders/{poId}` | 204 |

## Test

Import [`postman/n-erp.postman_collection.json`](postman/n-erp.postman_collection.json) in Postman and run the 7 requests in order.

## Documentation

Open `index.html` in a browser after you clone the repository.
