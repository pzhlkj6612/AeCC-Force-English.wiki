# Reusable Functions

## Convert multibyte string to CString using UTF-8 codepage

```CPP
int MultiByteToCStringUTF8(LPCCH lpMultiByteStr, CString &result)
{
	int cchWideChar = MultiByteToWideChar(CP_UTF8, 0, lpMultiByteStr, -1, NULL, 0);
	LPTSTR lpWideCharStr = new wchar_t[cchWideChar];
	int returns = MultiByteToWideChar(CP_UTF8, 0, lpMultiByteStr, -1, lpWideCharStr, cchWideChar);
	result = CString(lpWideCharStr);
	delete lpWideCharStr;
	return returns;
}
```

<br/>

* [MultiByteToWideChar function (Windows)](https://msdn.microsoft.com/en-us/library/dd319072.aspx)

<br/>

* [MFC中char与wchar的相互转换方法 - CSDN博客](https://blog.csdn.net/zxiuqi/article/details/46565197)
* [CHttpFile::ReadString()方法得到的中文显示乱码-CSDN论坛](https://bbs.csdn.net/topics/390263506#post-392783729)

<br/>

## Convert various error message to readable CString

#### errno_t -> CString

```CPP
void ErrnotToCString(CString source, errno_t error, CString &result)
{	
	char *buffer = new char[95];
	strerror_s(buffer, 95, error);
	result.Format(_T("%s\r\n%s"), source, CString(buffer));
	delete[] buffer;
}
```

<br/>

* [errno Constants | Microsoft Docs](https://docs.microsoft.com/en-us/cpp/c-runtime-library/errno-constants)
* [errno, _doserrno, _sys_errlist, and _sys_nerr | Microsoft Docs](https://docs.microsoft.com/en-us/cpp/c-runtime-library/errno-doserrno-sys-errlist-and-sys-nerr)

Why```new char[95]```:
> ... Your string message can be, at most, 94 characters long.
* [strerror_s, _strerror_s, _wcserror_s, __wcserror_s | Microsoft Docs](https://docs.microsoft.com/en-us/cpp/c-runtime-library/reference/strerror-s-strerror-s-wcserror-s-wcserror-s)

<br/>

#### HRESULT -> (DWORD) -> CString

```CPP
void HResultToCString(CString source, HRESULT hResult, CString &result)
{
	DWORD errorcode;
	if ((hResult & 0xFFFF0000) == MAKE_HRESULT(SEVERITY_ERROR, FACILITY_WIN32, 0)) {
		errorcode = HRESULT_CODE(hResult);
	}
	else if (hResult == S_OK) {
		errorcode = ERROR_SUCCESS;
	}
	else {
		errorcode = ERROR_CAN_NOT_COMPLETE;// Not a Win32 HRESULT so return a generic error code.
	}
	DWORDErrorCodeToCString(source, errorcode, result);// Need DWORDErrorCodeToCString(CString, DWORD, CString)
}
```

<br/>

* [c++ - How to convert HRESULT into an error description? - Stack Overflow](https://stackoverflow.com/questions/22233527/how-to-convert-hresult-into-an-error-description)
* [How do I convert an HRESULT to a Win32 error code? &#8211; The Old New Thing](https://blogs.msdn.microsoft.com/oldnewthing/20061103-07/?p=29133/)

<br/>

#### DWORD -> CString

```CPP
void DWORDErrorCodeToCString(CString source, DWORD errorcode, CString &result)
{	
	LPTSTR buffer = nullptr;
	FormatMessage(
		FORMAT_MESSAGE_ALLOCATE_BUFFER | FORMAT_MESSAGE_IGNORE_INSERTS | FORMAT_MESSAGE_FROM_SYSTEM | FORMAT_MESSAGE_FROM_HMODULE,
		GetModuleHandle(_T("wininet.dll")),
		errorcode,
		0,
		(LPTSTR)&buffer,
		0,
		NULL);
	if (nullptr == buffer) {
		result.Format(_T("%s\r\n%u"), source, errorcode);
	}
	else {
		result.Format(_T("%s\r\n%s"), source, buffer);
	}
}
```
<br/>

* [FormatMessage function (Windows)](https://msdn.microsoft.com/en-us/library/windows/desktop/ms679351.aspx)
* [System Error Codes (Windows)](https://msdn.microsoft.com/en-us/library/windows/desktop/ms681381.aspx)

Why```GetModuleHandle(_T("wininet.dll"))```:
> To get the error text for an error, call the [FormatMessage](https://msdn.microsoft.com/en-us/library/windows/desktop/ms679351.aspx) function, passing it an **HMODULE** handle to Wininet.dll, which can be obtained using the [GetModuleHandle](https://msdn.microsoft.com/en-us/library/windows/desktop/ms683199.aspx) function.
* [Handling Errors (Windows)](https://msdn.microsoft.com/en-us/library/windows/desktop/aa383884.aspx)

<br/>

* [c++ - How to get the error message from the error code returned by GetLastError()? - Stack Overflow](https://stackoverflow.com/questions/1387064/how-to-get-the-error-message-from-the-error-code-returned-by-getlasterror#answer-17387176)
* [由GetLastError()获得的错误代码得到字符串描述 - CSDN博客](https://blog.csdn.net/panweiguozhou/article/details/3948085)

<br/>

## Get FileVersion from VS_VERSION_INFO

```CPP
int CMyFuncVersion::GetMyVersion()
{
	HRSRC hRsrc = FindResource(NULL, MAKEINTRESOURCE(VS_VERSION_INFO), RT_VERSION);
	HGLOBAL hGlobal = LoadResource(NULL, hRsrc);
	BYTE *pByte = (BYTE *)LockResource(hGlobal);
	VS_FIXEDFILEINFO *pFixedFileInfo = (VS_FIXEDFILEINFO*)(pByte + 40);

	return (int)((pFixedFileInfo->dwFileVersionMS >> 16) & 0xFF) * 1000
		+ (int)((pFixedFileInfo->dwFileVersionMS) & 0xFF) * 100
		+ (int)((pFixedFileInfo->dwFileVersionLS >> 16) & 0xFF) * 10
		+ (int)((pFixedFileInfo->dwFileVersionLS) & 0xFF);
}
```

<br/>

* [VC中获取资源文件中FileVersion的方法-CSDN论坛](https://bbs.csdn.net/topics/391901950#post-400829537)
