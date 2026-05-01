Q: Pipeline 為什麼能提升 throughput 但不能降低單一指令的 latency？  
A: Pipeline 是指不同指令的各個階段可以重疊執行，每個指令還是都要完成5個步驟，因此雖然能提升 throughput 但不能降低單一指令的 latency。

Q: 為什麼 forwarding 能解決 EX/MEM → EX 的 hazard，但解決不了 MEM → EX 的 load-use hazard？  
A: 因為 Load 指令的資料要等到 MEM 階段結束時才能從記憶體讀出來， forwarding 只能 forward 到下個指令的 EX 階段，但下個指令在 EX 階段開始時就需要了，所以 forwarding 也來不及。

Q: Forwarding unit 的判斷條件用 pseudo-code 怎麼寫？  
A: 
    if (EX/MEM.RegWrite == 1  and 
        EX/MEM.RegisterRd != 0  and 
        EX/MEM.RegisterRd == ID/EX.RegisterRs1) {
        ForwardA = 10;
    }

    else if (MEM/WB.RegWrite == 1  and 
            MEM/WB.RegisterRd != 0  and 
            MEM/WB.RegisterRd == ID/EX.RegisterRs1) {
        ForwardA = 01;
    }

    else {
        ForwardA = 00;
    }

Q: Hazard detection unit 怎麼偵測 load-use？要 stall 哪些 pipeline register？  
A: 檢查目前在 EX 階段的指令是不是 Load，並且它的 rd 是否和目前在 ID 階段指令的來源暫存器 rs 或 rt 一樣。
   為了讓 Load 指令繼續，同時卡住後面的指令，需要保持 PC 不變 、 保持 IF/ID 不變，並將 ID/EX 清零。

Q: Branch 在 EX stage 解出來時，要 flush 哪幾條指令？怎麼 flush？  
A: 當 Branch Taken 時，管線中緊跟在 Branch 後面的兩條指令都是錯抓的，必須被 Flush。  
   怎麼 Flush：將 IF/ID 管線暫存器的內容清空、將 ID/EX 管線暫存器中的 Control Signals 設為 0、更新 PC，將 PC 設為 Target Address。

Q: 為什麼把 branch resolution 提前到 ID 可以減少 penalty？提前的代價是什麼？  
A: 如果把決定是否 Taken 的電路移到 ID 階段。當 Branch 決定要跳躍時，此時只有 1 條錯抓的指令在 IF 階段，Misprediction Penalty 從 2 個 cycle 降為 1 個 cycle。  
   代價是增加 Data Hazard 的複雜度與 Stall 機率，如果 Branch 指令依賴於前一個指令的結果，前一個 ALU 指令如果還在 EX 階段，還是要 stall ，就抵銷了省
下來的 penalty。