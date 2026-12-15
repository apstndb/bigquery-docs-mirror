---
name: documents/docs.cloud.google.com/bigquery/docs/fpe-concepts
uri: https://docs.cloud.google.com/bigquery/docs/fpe-concepts
title: FPE concepts
description: A fully managed, petabyte-scale analytics data warehouse that lets you run analytics over vast amounts of data in near real time.
data_source: docs.cloud.google.com
---

GoogleSQL for BigQuery supports Format-Preserving Encryption (FPE).

This topic explains the concepts behind FPE in GoogleSQL. For a description of the different FPE functions that GoogleSQL supports, see [FPE functions](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/fpe_functions) .

### Purpose of FPE

You can use FPE to encrypt sensitive data such as credit card Primary Account Numbers (PANs), US Social Security numbers (SSNs), and customer IDs while preserving the exact length, data type, and formatting of the original plaintext.

Because the encrypted ciphertext retains the original data format, you can store and process encrypted tokens in downstream tables, legacy databases, and analytics pipelines without altering table schemas or breaking referential joins.

For example, you can encrypt a portion of a 16-digit credit card number and retain its 16-digit format, or encrypt a 9-digit US SSN and retain its 9-digit format.

[`FPE_ENCRYPT`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/fpe_functions#fpe_encrypt) and [`FPE_DECRYPT`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/fpe_functions#fpe_decrypt) use a keyset that contains the key for encryption and decryption. You can use this key to encrypt and decrypt individual values in a table.

`FPE_ENCRYPT` and `FPE_DECRYPT` implement the [NIST SP 800-38G](https://csrc.nist.gov/pubs/sp/800/38/g/upd1/final) FF1 algorithm over arrays of 0-based integers ( `ARRAY<INT64>` in `[0, radix - 1]` ). To encrypt `STRING` columns and preserve delimiters such as hyphens, wrap `FPE_ENCRYPT` and `FPE_DECRYPT` inside a SQL UDF.

[AEAD encryption](https://docs.cloud.google.com/bigquery/docs/aead-encryption-concepts) is generally preferred over FPE because of [FPE's limitations](https://docs.cloud.google.com/bigquery/docs/fpe-concepts#limitations) .

### Benefits of FPE

FPE offers several key benefits:

- **Zero schema changes** : Encrypted 16-digit credit cards remain 16-digit strings, and 9-digit SSNs remain 9-digit strings.

- **Referential integrity and analytics** : FPE is deterministic for a given keyset and tweak. You can perform `JOIN` , `GROUP BY` , and `COUNT(DISTINCT)` directly on encrypted columns with mathematical accuracy. Direct `JOIN` , `GROUP BY` , and `COUNT(DISTINCT)` on ciphertexts require the same keyset, the same tweak, and the same format. Using a per-row tweak intentionally produces distinct ciphertexts for identical plaintexts to hide frequency patterns.

- **Envelope-encrypted key protection** : When you use wrapped keysets managed with Cloud KMS, raw encryption keys aren't exposed in query text or audit logs. If you require hardware-backed protection, use Cloud HSM keys.

- **Built-in** : FPE functions operate inside the query execution engine with no external or third-party dependencies.

### Keysets

FPE supports two types of keysets: raw keysets and wrapped keysets. The following table summarizes the differences between the two:

| Feature                 | Raw keyset (cleartext)          | Wrapped keyset (Cloud KMS)                                                                                                                                                                                                                                                                                                                                                                  |
|-------------------------|---------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Security standard**   | Testing (non-production) only   | Required for production                                                                                                                                                                                                                                                                                                                                                                     |
| **Key exposure**        | Key bytes are visible           | Key is encrypted and is never visible                                                                                                                                                                                                                                                                                                                                                       |
| **Access control**      | Anyone with access to the query | Requires [Cloud KMS ViaDelegation roles](https://docs.cloud.google.com/kms/docs/reference/permissions-and-roles#cloudkms.cryptoKeyEncrypterDecrypterViaDelegation) : `roles/cloudkms.cryptoKeyEncrypterViaDelegation` ( `KEYS.NEW_WRAPPED_KEYSET` ), `roles/cloudkms.cryptoKeyDecrypterViaDelegation` ( `KEYS.KEYSET_CHAIN` ), or `roles/cloudkms.cryptoKeyEncrypterDecrypterViaDelegation` |
| **Keyset constantness** | Can vary per row                | Must be passed directly by using `KEYS.KEYSET_CHAIN` with constant or per-statement parameter arguments                                                                                                                                                                                                                                                                                     |

#### Raw keysets

Use raw keysets only for testing. Raw keysets contain unencrypted cryptographic key material in SQL. This makes them visible in the query history, in audit logs, and in the console. Raw keysets can be generated by using the [`KEYS.NEW_KEYSET` function](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/fpe_functions#keysnew_keyset) .

#### Wrapped keysets

A KMS-wrapped keyset contains a Cloud KMS-wrapped key. This keyset can be generated by using the [`KEYS.NEW_WRAPPED_KEYSET` function](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/fpe_functions#keysnew_wrapped_keyset) . The key material is encrypted using [envelope encryption](https://cloud.google.com/kms/docs/envelope-encryption) . Raw key material is never exposed in SQL text, logs, or storage. Access is governed by Cloud KMS IAM permissions.

To securely manage a keyset or to transmit it over an untrusted channel, use a wrapped keyset.

Wrapped keysets can encrypt and decrypt data without exposing the keyset data. While there might be other ways to restrict access to field-level data, wrapped keysets provide a more secure mechanism for keyset management compared to raw keysets.

### Create UDFs and views that use FPE functions

You can use FPE functions in UDFs or views in one of the following ways:

- **Project-scoped UDFs for ingestion-time encryption (recommended for `STRING` columns)** : Run a Data Definition Language (DDL) statement to create UDFs in a dataset dedicated to security utilities, and encrypt sensitive `STRING` columns during ETL ingestion. Because `KEYS.KEYSET_CHAIN` must be passed directly as the first argument to `FPE_ENCRYPT` or `FPE_DECRYPT` and can't be passed through a UDF parameter, embed `KEYS.KEYSET_CHAIN` inside a self-contained SQL UDF, or call `FPE_ENCRYPT(KEYS.KEYSET_CHAIN(...), ...)` at the top level using string-to-index helper UDFs. Downstream analysts can then query the pre-encrypted tables with zero Cloud KMS permissions.

  For example, the following script creates a self-contained UDF for `XXXX-XXXX-XXXX-XXXX` payment cards using a wrapped `FPE_FF1` keyset ( `radix = 10` , `input_length = 6` ). The UDF preserves the six-digit Bank Identification Number (BIN), the last four digits, and the hyphens, and binds the visible digits into the tweak when encrypting the middle six digits:

  ```sql
  -- Create a self-contained KMS UDF (radix = 10, input_length = 6)
  CREATE OR REPLACE FUNCTION
    `PROJECT_ID.DATASET_ID.fpe_mask_card_preserve_bin_kms`(
      raw_card STRING,
      tweak BYTES
    )
  RETURNS STRING AS (
    CONCAT(
      SUBSTR(raw_card, 1, 7),
      REGEXP_REPLACE(
        (
          SELECT STRING_AGG(
            SPLIT('0123456789', '')[OFFSET(digit)], '' ORDER BY off
          )
          FROM UNNEST(
            FPE_ENCRYPT(
              KEYS.KEYSET_CHAIN(
                'KMS_RESOURCE_NAME',
                FROM_BASE64('WRAPPED_KEYSET_BASE64')
              ),
              (
                SELECT ARRAY_AGG(STRPOS('0123456789', c) - 1 ORDER BY off)
                FROM UNNEST(
                  SPLIT(REPLACE(SUBSTR(raw_card, 8, 7), '-', ''), '')
                ) AS c WITH OFFSET off
              ),
              CONCAT(
                tweak,
                b':',
                CAST(
                  CONCAT(
                    SUBSTR(raw_card, 1, 4),
                    SUBSTR(raw_card, 6, 2),
                    SUBSTR(raw_card, 16, 4)
                  ) AS BYTES
                )
              )
            )
          ) AS digit WITH OFFSET off
        ),
        r'^(\d{2})(\d{4})$',
        r'\1-\2'
      ),
      SUBSTR(raw_card, 15, 5)
    )
  );

  -- Encrypt during ETL ingestion using a self-contained KMS UDF
  SELECT
    customer_id,
    `PROJECT_ID.DATASET_ID.fpe_mask_card_preserve_bin_kms`(
      card_number,
      b'card_domain_tweak'
    ) AS masked_card,
    transaction_amount
  FROM raw_data.transactions;
  ```

  Replace the following:

  - `<var>PROJECT_ID</var>` : the ID of the project that contains the dataset.
  - `<var>DATASET_ID</var>` : the ID of the dataset that contains the UDF.
  - `<var>KMS_RESOURCE_NAME</var>` : the Cloud KMS key resource path that protects the wrapped keyset, such as `gcp-kms://projects/my-project/locations/us/keyRings/my-key-ring/cryptoKeys/my-crypto-key` .
  - `<var>WRAPPED_KEYSET_BASE64</var>` : the base64-encoded wrapped `FPE_FF1` keyset ( `radix = 10` , `input_length = 6` ) that `KEYS.NEW_WRAPPED_KEYSET` returns.

  > **Warning:** Share a self-contained KMS UDF only with trusted principals who are already authorized to see the plaintext. Calling the UDF requires `bigquery.routines.get` (which exposes the UDF's definition, including the KMS URI and wrapped keyset), and running a UDF that calls `KEYS.KEYSET_CHAIN` requires the caller to hold `roles/cloudkms.cryptoKeyDecrypterViaDelegation` . With both, a caller can run `FPE_DECRYPT` directly to recover plaintext. Don't grant access to the UDF to ciphertext-only analysts; give them access to the pre-encrypted tables instead.

- **Authorized views over pre-encrypted tables or for privileged unmasking** : You can expose pre-encrypted columns through an authorized view for analysts (requiring zero Cloud KMS permissions), or call `FPE_DECRYPT` with `KEYS.KEYSET_CHAIN` inside an authorized view reserved strictly for privileged users who hold `roles/cloudkms.cryptoKeyDecrypterViaDelegation` .

  > **Warning:** Don't use an authorized view to dynamically encrypt plaintext through `KEYS.KEYSET_CHAIN` for untrusted viewers. Granting `roles/bigquery.dataViewer` on a view includes `bigquery.tables.get` (which exposes the view's SQL definition, including the KMS URI, wrapped keyset, and tweak), and querying a view that calls `KEYS.KEYSET_CHAIN` requires granting viewers `cloudkms.cryptoKeyVersions.useToDecryptViaDelegation` . With both, a viewer can run `FPE_DECRYPT` directly to recover plaintext. Encrypt data at ingestion instead.

  For example, the following statements create a view over a table, such as `encrypted_transactions` , that stores the output of the previous ingestion query, and then query the view. Business analysts who query this view don't need any Cloud KMS permissions:

  ```sql
  CREATE OR REPLACE VIEW
    `PROJECT_ID.DATASET_ID.v_transactions` AS
  SELECT customer_id, masked_card, transaction_amount
  FROM `PROJECT_ID.DATASET_ID.encrypted_transactions`;

  SELECT customer_id, masked_card, transaction_amount
  FROM `PROJECT_ID.DATASET_ID.v_transactions`;
  ```

  The following statements create a privileged unmasking view that reverses `fpe_mask_card_preserve_bin_kms` by calling `FPE_DECRYPT` with `KEYS.KEYSET_CHAIN` directly in the view body, and then query the view. Replace the placeholders as described in the previous example. Only authorized fraud investigators who hold `roles/cloudkms.cryptoKeyDecrypterViaDelegation` can query this view:

  ```sql
  CREATE OR REPLACE VIEW
    `PROJECT_ID.DATASET_ID.v_investigator_transactions` AS
  SELECT
    customer_id,
    CONCAT(
      SUBSTR(masked_card, 1, 7),
      REGEXP_REPLACE(
        (
          SELECT STRING_AGG(
            SPLIT('0123456789', '')[OFFSET(digit)], '' ORDER BY off
          )
          FROM UNNEST(
            FPE_DECRYPT(
              KEYS.KEYSET_CHAIN(
                'KMS_RESOURCE_NAME',
                FROM_BASE64('WRAPPED_KEYSET_BASE64')
              ),
              (
                SELECT ARRAY_AGG(STRPOS('0123456789', c) - 1 ORDER BY off)
                FROM UNNEST(
                  SPLIT(REPLACE(SUBSTR(masked_card, 8, 7), '-', ''), '')
                ) AS c WITH OFFSET off
              ),
              CONCAT(
                b'card_domain_tweak',
                b':',
                CAST(
                  CONCAT(
                    SUBSTR(masked_card, 1, 4),
                    SUBSTR(masked_card, 6, 2),
                    SUBSTR(masked_card, 16, 4)
                  ) AS BYTES
                )
              )
            )
          ) AS digit WITH OFFSET off
        ),
        r'^(\d{2})(\d{4})$',
        r'\1-\2'
      ),
      SUBSTR(masked_card, 15, 5)
    ) AS plaintext_card,
    transaction_amount
  FROM `PROJECT_ID.DATASET_ID.encrypted_transactions`;

  SELECT customer_id, plaintext_card, transaction_amount
  FROM `PROJECT_ID.DATASET_ID.v_investigator_transactions`;
  ```

### Limitations

FPE has the following limitations:

- **Key rotation** : Data key rotation using `KEYS.ROTATE_KEYSET` and `KEYS.ROTATE_WRAPPED_KEYSET` isn't supported for FPE keysets. To rotate the underlying FPE data key, create a new keyset, decrypt existing ciphertexts with the old keyset, and re-encrypt them with the new keyset. Rotating the outer Cloud KMS key-encryption key (KEK) is supported with `KEYS.REWRAP_KEYSET` without re-encrypting table rows.
- **Ciphertext authentication** : FPE ciphertexts aren't authenticated. You must ensure that ciphertexts, keys, and tweaks aren't tampered with either intentionally or accidentally. If tampering occurs, the decryption operation may succeed, but its output won't match the original plaintext.
- **Domain size** : `radix` must be in `[2, 65536]` , `input_length` must be at least `2` , the total domain must satisfy the NIST SP 800-38G minimum `POW(radix, input_length) >= 1,000,000` , and each half of the input must encode at most 64 bits ( `CEIL(input_length / 2) * LOG(radix, 2) <= 64` , up to 128 bits total). For numeric digits ( `radix = 10` ), `input_length` must be in `[6, 38]` ; for hexadecimal ( `radix = 16` ), `[5, 32]` ; and for alphanumeric strings ( `radix = 62` ), `[4, 20]` . For example, if you try to apply FPE to four-digit PINs or five-digit US ZIP codes, you receive the following error when you call `KEYS.NEW_KEYSET` or `KEYS.NEW_WRAPPED_KEYSET` : `FPE_FF1 key security check failed: POW(radix, input_length) must be >= 1,000,000` .
- **Deterministic nature and partial-masking check digits** : FPE is deterministic for a given keyset and tweak, which means static tweaks leak frequency information. Additionally, if you mask only the middle six digits of a 16-digit payment card while leaving the six-digit BIN and all four trailing digits (including the Luhn check digit) in plaintext, the Luhn checksum constrains the middle six digits and lowers the candidate space per card from `1,000,000` ( `10^6` ) to `100,000` ( `10^5` ). Always bind visible digits into the tweak, or encrypt additional digits when larger domain sizes are required. AEAD encryption is generally preferred unless length or format preservation is strictly required.
- **Custom data masking ( `DATA_MASKING` ) restrictions** : BigQuery custom data masking routines ( `OPTIONS (data_governance_type = 'DATA_MASKING')` ) accept `FPE_ENCRYPT` and `FPE_DECRYPT` only when you pass a wrapped keyset directly through `KEYS.KEYSET_CHAIN` . Raw `BYTES` keysets, including the raw test keysets that `KEYS.NEW_KEYSET` returns, are rejected with the error `Function call 'FPE_ENCRYPT' is unsupported for function with DATA_MASKING data governance type` . `DATA_MASKING` routines also don't support subqueries or aggregate functions such as `ARRAY_AGG` and `STRING_AGG` , so you can't map a `STRING` to an `ARRAY<INT64>` inside the routine. As a result, `FPE_ENCRYPT` and `FPE_DECRYPT` in `DATA_MASKING` routines work only on `ARRAY<INT64>` columns. Place the routine in a dedicated dataset where masked readers don't hold `bigquery.routines.get` , and grant masked readers `roles/cloudkms.cryptoKeyDecrypterViaDelegation` on the Cloud KMS key, because BigQuery unwraps `KEYS.KEYSET_CHAIN` using the querying user's credentials. You must attach the masking data policy to the `ARRAY<INT64>` column through a policy tag in a taxonomy. Attaching the data policy directly to the table column fails type validation because BigQuery validates the column as its base `INT64` element type, which doesn't match the routine's `ARRAY<INT64>` return type. For `STRING` columns, encrypt values during ingestion or ETL using standard SQL UDFs.

### Best practices for FPE

When you use FPE functions, consider the following best practices:

- **Always use wrapped keysets** : Never store raw cryptographic keys in plaintext queries. Generate keys with `KEYS.NEW_WRAPPED_KEYSET` (in separate SQL statements when creating multiple distinct keys with identical `metadata` ) and pass them to `FPE_ENCRYPT` and `FPE_DECRYPT` by using `KEYS.KEYSET_CHAIN` .
- **Use domain tweaks for cryptographic isolation** : Supply meaningful, unique tweak byte strings to prevent cross-table dictionary attacks. Use a shared domain tweak only when encrypted joins are required; otherwise use per-row tweaks (such as `CAST(CAST(id AS STRING) AS BYTES)` ). When partially masking a credit card number such as `111111-222222-3333` , always bind the visible digits ( `b'1111113333'` ) into the tweak.
- **Validate alphabet configuration with `[OFFSET(digit)]`** : Ensure `CHAR_LENGTH(alphabet)` equals `radix` with no duplicate characters, and map output digits using `SPLIT(alphabet, '')[OFFSET(digit)]` rather than `SUBSTR(alphabet, digit + 1, 1)` so an alphabet shorter than `radix` fails fast instead of silently truncating ciphertexts.
- **Use safe mode for batch ingestion** : Prefix calls with `SAFE.FPE_ENCRYPT` or `SAFE.FPE_DECRYPT` when you're processing large external datasets. This ensures that rows with invalid lengths or out-of-range characters gracefully return `NULL` without halting production pipelines.
- **Normalize international text before mapping** : For non-ASCII internationalized text that contains accents, ensure your SQL wrapper applies `NORMALIZE(plaintext, NFC)` to guarantee consistent character encoding.
- **Remove collation before mapping and storing ciphertext** : FPE functions operate on `ARRAY<INT64>` data types, and collation only affects your string wrapper. On a column with case-insensitive collation such as `'und:ci'` , `SPLIT` passes the collation to its output elements, so `STRPOS` matches characters case-insensitively. This means that an inline or view-based wrapper maps `a` and `A` to the same digit and corrupts radix-62 values. UDFs reject collated arguments. Instead, pass `COLLATE(column, '')` when you call the wrapper UDF. Store mixed-case ciphertext in columns declared as `STRING COLLATE ''` so that the `JOIN` , `GROUP BY` , and `COUNT(DISTINCT)` functions compare exact values.
- **Avoid single-shot, in-place updates on large or active tables** : Running a single `UPDATE` or `CREATE OR REPLACE TABLE` statement to rewrite a table works for smaller or paused tables that can be updated within the six-hour query timeout window. On large or actively written tables, concurrent `INSERT` statements and streaming appends that arrive after the `UPDATE` snapshot starts aren't encrypted, legacy streaming buffers block DML statements for up to 30 minutes, and format-identical ciphertext with no key-ID prefix causes mixed plaintext and ciphertext to break downstream joins and decryption. Instead, migrate live tables gradually using one of these patterns:
  - **Expand and contract (recommended)** : Add a new encrypted column, dual-write on ingest, backfill historical partitions in bounded batches, switch downstream queries and views to the new column, and then drop the plaintext column.
  - **Shadow table and swap** : Create a parallel table using the `CREATE TABLE ... LIKE` statement, backfill partitions using the `INSERT` statement, sync any recent writes, and then swap views or table references to avoid mutating DML statements on the live table.
