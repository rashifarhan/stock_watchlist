# Stock Watchlist

A Flutter app for searching a stock symbol, seeing its latest intraday price, and saving it to a watchlist that is kept on the device.

## Features

- **Search:** enter a company symbol to get its latest intraday price from the Alpha Vantage API.
- **Watchlist:** add stocks to a saved list and remove them. The list is stored locally with Hive, so it is still there after a restart.
- **Two tabs:** Search and Watchlist, using a bottom navigation bar.

## How it is built

- Feature-first structure (`stock_listing`, `stock_saving`), each split into `data` and `presentation` layers
- **BLoC** for the search state, **Dio** for networking, with a shared `ApiResult` wrapper and a repository layer
- **Freezed** and **json_serializable** for models, **get_it** for dependency injection
- **Hive** for local storage, **flutter_screenutil** for responsive sizing

## Run it

```bash
flutter pub get
flutter run
```
