
### **1. DOCKエリアの作業** 
1. 荷物を受け取る。 
2. 荷物に貼られた **Bidラベル（Batch ID Label）** と伝票の情報が一致するか確認。 
3. 確認後、**SA（Shipping Attachment）** を開梱し、SAに貼られた **QTSラベル（Quality Tracking System Label）** を中身に貼り替える。 
4. 荷物を **LDA（Logistics Distribution Area）作業エリア** に移動。 

---

#### **2. システム処理（MFT: Material Flow Tracking）** 
**LDA入庫手順** 
1. システムで **「Receive Materials」** をダブルクリックで開く。 
2. 荷物を入れる **ロケーションバーコード（Location Barcode）** をスキャン。 
3. スキャナーアイコンが緑色になっているか確認。 
4. 荷物の **Bidラベル（Batch ID Label）** をスキャン。 
5. **「Receive」QRコード** をスキャン。 
6. LDAへの入庫完了。 

---

#### **3. システムエンジニア対応作業** 
**手順** 
1. システムエンジニアから **部品情報（12NC/S/N または Bid）** を受け取る。 
2. 受け取り方法を確認： 
- **「すぐ受け取る」** か **「一旦置いておく」** か。 

**システム処理** 
1. **「Material Overview」** を開く。 
2. 受け取った情報を **「Search」** で検索。 
3. 検索結果を確認。 
4. 画面の **12NC（部品番号）、Bid（Batch ID）、シリアルナンバー（Serial Number）** が一致するか確認。 
5. **「Mark for Transfer」** をクリック。 
6. 作業エリアが **Fab（Fabrication Area）** の場合、**「infab」** を選択。 
7. **「Destination」** を選択（作業エリアとマシンナンバー）。 
8. 受け取りエンジニアの名前を入力。 

**受け取り形態** 
- **左QRコード（一旦置いておく）**：受取人の名前を入力。 
- **右QRコード（すぐ手渡し）**：要求エンジニアの名前を入力。 

---

#### **4. FRU作業（Field Replaceable Unit）** 
**全30ステップ（原文順序厳守・省略なし）** 
1. **From Kenのファイル** を確認する。 
2. システムで **「Receive Materials」** をダブルクリックで開く。 
3. 荷物を入れる **ロケーションバーコード（Location Barcode）** をスキャン。 
4. スキャナーアイコンが緑色になっているか確認。 
5. **「Select」** をクリックし、受け取る荷物の情報を選択。 
6. **「Receive」QRコード** をスキャン。 
7. 確認後、**「Mark for Transfer」** をクリック。 
8. 作業エリアが **Fab** の場合、**「infab」** をクリックまたはスキャン。 
9. **「Destination」** を選択（作業エリアとマシンナンバー）。 
10. 受け取りシステムエンジニアの名前を入力。 
11. **ロケーションの状態** を確認（空き容量・配置可能か）。 
12. **Material Label** を印刷し、外箱に貼る。 
13. **返却が必要な場合**： 
14. **Work Area** を **SWA（System Work Area）** に変更。 
15. 変更後、**「Receive」** を再実行。 
16. 仮のエリアを設定し、**ロケーション（Location）** と **Bin** を選択。 
17. **「Unpack All」** を選択（品番をメモ推奨）。 
18. **RETM（Return Material）** を事前に確認。 
19. ステータス変更後、**「Received」** をクリックして確認。 
20. 同一 **RETM** が複数ある場合、いずれかを **Confirm**。 
21. 確認後、返却作業を開始。 
22. **「infab」** を選択し、**「Destination」** に **Fab** を指定。 
23. **LDA** に返却し、システム処理担当者の名前を入力。 
24. **Bid** がない場合、仮の **Unique Bid** を作成。 
25. システム処理成功後、**Material Label** を印刷し返却箱に貼る（1枚のみ）。 
26. **Work Area** を **LDA** に変更。 
27. システム処理済み荷物を **LDA** に入庫（**Receive** 実行）。 
28. **ロケーション（Location）** と **Bin** を指定。 
29. **「Mark for Transfer」** をクリックし、返却先を **WH（Warehouse）** に指定。 
30. 時間などの追加設定を行う（必要時）。 
31. 最終的に受取人の名前を入力し、作業終了。 

---

### **フローチャート（Flowchart）** 
``` 
全体フロー 
1. DOCKエリア 
→ 荷物受取 → ラベル確認 → SA開梱 → LDA移動 

2. MFT処理 
→ Receive Materials起動 → ロケーションスキャン → Bidスキャン → QRコードスキャン → 入庫完了 

3. システムエンジニア対応 
→ 部品情報受取 → 検索・確認 → Mark for Transfer → 作業エリア選択 → 名前入力 

4. FRU作業 
→ From Kenファイル確認 
→ Receive Materials起動 
→ ロケーションスキャン 
→ スキャナー状態確認 
→ 荷物情報選択 
→ Receive QRコードスキャン 
→ Mark for Transfer 
→ Fab作業エリアの場合→infab選択 
→ Destination指定 
→ エンジニア名入力 
→ ロケーション状態確認 
→ ラベル印刷＆貼付 
→ 返却必要？ 
├─ **Yes** → SWA変更 → Receive再実行 → 仮エリア設定 → Unpack All → RETM確認 → 返却処理継続 
└─ **No** → 作業終了 
``` 

--- 
**注意事項** 
- **カタカナ語の英語変換例**： 
- Bid → Batch ID 
- QTS → Quality Tracking System 
- RETM → Return Material 
- LDA → Logistics Distribution Area 
- Fab → Fabrication Area 
