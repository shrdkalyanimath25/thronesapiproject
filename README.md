# Thrones API Wrapper (Thomas Playground)

This repository contains the configuration for the **Thrones API Wrapper** built on **Thomas Playground**.

## Files

- **ThronesAPIModule.json** → API module definition with input validation, response schema, and response builder.  
- **README.md** → Project information and usage instructions.  

## Usage

1. Import `ThronesAPIModule.json` into Thomas Playground.  
2. Sync the wrapper and test using `curl`:

   ```bash
   curl -X POST    -H "Content-Type: application/json"    -H "appId: <your-app-id>"    -H "appKey: <your-app-key>"    -H "transactionid: txn12345"    -d "{\"SAMPLE_FIELD\":\"any_value\"}"    "https://ind-thomas.dev.hyperverge.co/v1/test/ThronesAPIModule"
   ```

3. The response will return Thrones character data.

## Example Response

```json
[
  {
    "id": 0,
    "firstName": "Daenerys",
    "lastName": "Targaryen",
    "fullName": "Daenerys Targaryen",
    "title": "Mother of Dragons",
    "family": "House Targaryen",
    "imageUrl": "https://thronesapi.com/assets/images/daenerys.jpg"
  }
]
```

---

## Notes
- Make sure to update your **appId** and **appKey** before running tests.  
- This wrapper is for **testing/demo purposes only**.
- appId → biizep
- appKey → dibogezrelsss1ivbqcu
