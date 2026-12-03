# 設定 Compute with Form

## 關於此任務 {: #about-this-task}

本程序將引導您使用 ComputeWithForm 方法在 **Admin UI** 的 **Mode Settings** 下設定 **Formula for Write Access**。有關該方法的更多資訊,請參閱 *HCL Domino Designer* 文件中的 [ComputeWithForm](https://help.hcl-software.com/dom_designer/14.0.0/basic/H_COMPUTEWITHFORM_METHOD.html "Opens a new tab"){: target="_blank" rel="noopener noreferrer"}&nbsp;![link image](../../assets/images/external-link.svg){: style="height:15px;width:15px"}。

## 開始之前 {: #before-you-begin}

您了解如何在 **Admin UI** 中[變更表單設定](../../references/usingwebui/schemaui.md#change-form-configuration),因為這是本程序的起點。

## 程序 {: #procedure}

1. 在 **Mode Settings** 下,點擊 **Formula for Write Access** 對應的鉛筆圖示。

    <!--![Formula for Write Access dialog](../../assets/images/writeaccess.png){: style="height:70%;width:70%"}-->
    ![Formula for Write Access dialog](../../assets/images/modeformula.png){: style="height:70%;width:70%"}

    **Formula for Write Access** 對話框開啟。

    ![Formula for Write Access dialog](../../assets/images/writeaccess1.png){: style="height:70%;width:70%"}

2. 將 **Compute with Form** 切換開關切換到開啟位置。
3. 將 **Continue on Error** 切換開關切換到開啟位置。

    !!! note

        - **Continue on Error** 切換開關僅在 **Compute with Form** 切換開關設定為開啟位置時才啟用。
        - 當 **Compute with Form** 切換開關設定為開啟位置時,**Continue on Error** 切換開關預設設定為開啟位置。
        - 當 **Continue on Error** 切換開關設定為開啟位置時,即使文件驗證失敗,程序也會繼續。

4. 點擊 **Save**。

**Formula for Write Access** 卡片中的文字 *Computed with Form - enabled* 提供了一個視覺指示,表明 **Formula for Write Access** 已設定為使用表單計算。

![Formula for Write Access dialog](../../assets/images/writeaccess2.png){: style="height:70%;width:70%"}

## 其他資訊 {: #additional-information}

繼續執行[變更表單設定](../../references/usingwebui/schemaui.md#change-form-configuration)中的步驟。
