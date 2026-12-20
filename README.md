# Real-Time Traffic Congestion Forecasting

Repository for the paper **[Real-Time Traffic Congestion Forecasting Using Prophet and Spark Streaming](https://link.springer.com/chapter/10.1007/978-3-031-15063-0_37)**, published in *Intelligence of Things: Technologies and Applications* (ICIT 2022, Springer).

![License](https://img.shields.io/badge/License-Apache%202.0-blue)
![Prophet](https://img.shields.io/badge/Forecasting-Prophet-5A4FCF)
![Spark](https://img.shields.io/badge/Streaming-Apache%20Spark-E25A1C?logo=apachespark&logoColor=white)

## About

The paper proposes a traffic prediction system built entirely on Apache Spark, so it can scale to forecasts for many locations at once. It combines two building blocks:

- **[Prophet](https://facebook.github.io/prophet/)** – an additive time-series model used to forecast congestion levels.
- **[Spark Streaming](https://spark.apache.org/streaming/)** – processes incoming traffic data in near real time so forecasts stay up to date.

Experiments use the public **PEMS-BAY** traffic dataset.

## Status

The source code is not published here yet; this repository currently holds the paper reference only.

## Citation

> Nguyen, N.-L., Vo, H.-T., Lam, G.-H., Nguyen, T.-B., Do, T.-H. (2022). Real-Time Traffic Congestion Forecasting Using Prophet and Spark Streaming. In: *Intelligence of Things: Technologies and Applications* (ICIT 2022). Springer, Cham, pp. 388–397. https://doi.org/10.1007/978-3-031-15063-0_37

```bibtex
@inproceedings{nguyen2022traffic,
  title     = {Real-Time Traffic Congestion Forecasting Using Prophet and Spark Streaming},
  author    = {Nguyen, Ngan-Linh and Vo, Hoang-Thong and Lam, Gia-Huy and Nguyen, Thanh-Binh and Do, Trong-Hop},
  booktitle = {Intelligence of Things: Technologies and Applications},
  pages     = {388--397},
  year      = {2022},
  publisher = {Springer, Cham},
  doi       = {10.1007/978-3-031-15063-0_37}
}
```

## License

Distributed under the [Apache License 2.0](LICENSE).

## Authors

Ngan-Linh Nguyen, Hoang-Thong Vo, Gia-Huy Lam, Thanh-Binh Nguyen, Trong-Hop Do.

Repository maintained by Hoang-Thong Vo ([@thongvhoang](https://github.com/thongvhoang)).
