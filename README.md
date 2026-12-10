# ELASTIC WasmHAL Hardware

WASI hardware interfaces developed within the [ELASTIC project](https://elasticproject.eu/).

| Interface | Proposal                                                          | Implementations / PoCs                                                                                                                                                                                 |
| --------- | ----------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| wasi-i2c  | [WebAssembly/wasi-i2c](https://github.com/WebAssembly/wasi-i2c)   | [i2c-wasm-components](https://github.com/idlab-discover/i2c-wasm-components), [wamr-wasi-i2c](https://github.com/idlab-discover/wamr-wasi-i2c)                                                         |
| wasi-usb  | [WebAssembly/wasi-usb](https://github.com/WebAssembly/wasi-usb)   | [wasmtime-wasi-usb](https://github.com/idlab-discover/wasmtime-wasi-usb), [wasi-usb-guests](https://github.com/idlab-discover/wasi-usb-guests), [usb-wasm](https://github.com/idlab-discover/usb-wasm) |
| wasi-spi  | [WebAssembly/wasi-spi](https://github.com/WebAssembly/wasi-spi)   | [masters-wasi-spi](https://github.com/idlab-discover/masters-wasi-spi)                                                                                                                                 |
| wasi-gpio | [WebAssembly/wasi-gpio](https://github.com/WebAssembly/wasi-gpio) | [masters-gpio-can](https://github.com/idlab-discover/masters-gpio-can), [wasi-gpio-implementations](https://github.com/idlab-discover/wasi-gpio-implementations)                                       |
| wasi-can  | Not proposed for standardization                                  | [masters-gpio-can](https://github.com/idlab-discover/masters-gpio-can)                                                                                                                                 |


## Acknowledgements

This work has been partially supported by the ELASTIC project, which received funding from the Smart Networks and Services Joint Undertaking (SNS JU) under the European Union’s Horizon Europe research and innovation programme under Grant Agreement No 101139067. Views and opinions expressed are however those of the author(s) only and do not necessarily reflect those of the European Union. Neither the European Union nor the granting authority can be held responsible for them. This funding supported individual contributor organisations, not the W3C or this community group as a whole.

