板書計画Studio 手書き入力の部品
================================

このフォルダーは［手書き入力］の文字の読み取りに使います。本体（板書計画Studio.html）と同じ場所に置いてください。
読み取りはこのパソコン（タブレット）の中だけで行い、書いた字を外部に送ることはありません。

rec.onnx
  PP-OCRv5 文字認識モデル（PP-OCRv5_mobile_rec、PaddleOCR）を ONNX 形式に変換したもの。重みは変更していません。
  Copyright (c) PaddlePaddle Authors / Apache License 2.0（全文：LICENSE-PP-OCRv5-Apache-2.0.txt）
  https://github.com/PaddlePaddle/PaddleOCR

ort.wasm.min.js / ort-wasm-simd-threaded.mjs / ort-wasm-simd-threaded.wasm
  ONNX Runtime Web 1.31.1
  Copyright (c) Microsoft Corporation / MIT License（全文：LICENSE-onnxruntime-MIT.txt）
  https://github.com/microsoft/onnxruntime

hwr_data.json
  文字の一覧（モデル付属の文字辞書）、読み取る字の範囲、字の並びやすさの統計。
  統計は板書計画Studio 自身の画面の文言だけから作成したもので、他者の文章は使っていません。
