# bootloader_support is needed because esp_https_ota.h on this branch includes
# bootloader_common.h without a public requirement on bootloader_support
# (fixed on master in a5cef637ae9).
idf_component_register(SRCS "main.c"
                       PRIV_REQUIRES bootloader_support esp_event esp_https_ota esp_netif esp_wifi mbedtls nvs_flash)
