Welcome to the javasdk wiki!

here is the search.service.ts

import { Injectable } from '@angular/core';
import { HttpHeaders } from '@angular/common/http';
import { HttpClient } from '@angular/common/http';
import { Http, Headers, Response } from '@angular/http';
import { Observable } from 'rxjs/Observable';
import { environment } from '../../../environments/environment';
import { webheadermodel } from '../model/webheadermodel';
import { totalmodel } from '../model/totalmodel';
import { WebHeader } from '../../common/model/WebHeader';
import { WebReqWrapper } from '../../common/model/WebReqWrapper';
import { searchmodel } from '../model/searchmodel';
import { HttpWrapper } from '../../common/HttpWrapper';

const httpClientOptions = {
  headers: new HttpHeaders({
    'Content-Type': 'application/json',
    'LoginUserLegalEntityCode': 'IND',
    'LoginUser1BankID': 'DEVAPRIYA'
    //'LoginUserLegalEntityCode' : 'CN',
    //'LoginUser1BankID' : 'cnmaker'
  })
};

const httpOptions = {
  headers: new Headers({
    'Content-Type': 'application/json',
    'LoginUserLegalEntityCode': 'IND',
    'LoginUser1BankID': 'DEVAPRIYA'
    //'LoginUserLegalEntityCode' : 'CN',
    //'LoginUser1BankID' : 'cnmaker'
  })
};


const httpDedupOptions = {
  headers: new Headers({
    'Accept': '*/*',
    'Accept-Encoding': 'gzip, deflate',
    'Accept-Language': 'en-US,en;q=0.9',
    'Connection': 'keep-alive',
    'Content-Length': '376',
    'Content-Type': 'application/text',
    'Cookie': 'ASP.NET_SessionId=cb1b5pkploftmoqzcp23gwdk',
    'Host': '10.92.133.20',
    'Origin': 'http://10.92.133.20',
    'Referer': 'http://10.92.133.20/AOSSGR18A/AO/AOCreation?IsCreated=False&WorkOnCase=True&CaseId=1190594&gcin=GC1000006233',
    'User-Agent': 'Mozilla/5.0 (Windows NT 6.1; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/64.0.3282.167 Safari/537.36',
    'X-Requested-With': 'XMLHttpRequest',
    'LoginUserLegalEntityCode': 'IND',
    'LoginUser1BankID': 'DEVAPRIYA'
  })
};

@Injectable()
export class SearchService {


  // getManageCaseSearchURL = environment.api + '/AOSKycModuleServer/aos/kycmodule/tools/rest/manageCaseMaker';

  constructor(private http: HttpWrapper,
    private httpClient: HttpClient) { }

  // getsearchCaseGeneralList(webHeader: WebHeader,data:string): Observable<Response> {

  //   var requestObj:any={} ;
  //   //requestObj.requestStr = JSON.stringify(request);

  //   var webReqWrapper = new WebReqWrapper();
  //   webReqWrapper.data = data;
  //   webReqWrapper.webHeader = webHeader;
  //   var requestStr = JSON.stringify(webReqWrapper);
  //   requestObj.requestStr = requestStr;

  //   const httpOptions = {
  //     headers: new Headers({
  //       'Content-Type': 'application/json;charset=UTF-8',
  //     })
  //   };
  //   return this.http.requestPost(environment.api + '/AOSKycModuleServer/aos/kycmodule/searchcasegeneral/searchcasegenerallistupdated',JSON.stringify(requestObj), httpOptions);
  // }   

  private url: string = "/assets/data/searchcasegeneral.json";

  // getsearchCaseGeneralList() : Observable<any> {


  //  // var requestObj: any = {};
  //   //requestObj.requestStr = JSON.stringify(request);
  //  return this.http.requestGet(this.url).map((response :any) => response.json()); //this works



  // }

  public getsearchCaseGeneralList(): Observable<any> {
    return this.http.requestGet(this.url)
      .map((res: any) => res.json());

  }

  // downloadPDF(): any {
  //   const  httpOptions  =  {
  //     headers:  new  Headers({
  //       'Content-Type':  'application/json;charset=UTF-8',
  //     })
  //   };
  //   return this.http.requestGet(this.url).map(
  //   (res) => {
  //           return new Blob([res.blob()], { type: 'application/pdf' })
  //       })
  //     }


  //for the first dropdown in the search case general page
  getSearchCaseGeneralDropdownlist(userId: number):  Observable<Response> {
    const  httpOptions  =  {
      headers:  new  Headers({
        'Content-Type':  'application/json;charset=UTF-8',
      })
    };
    return  this.http.requestGet(environment.api  +  '/AOSKycModuleServer/aos/kycmodule/staff/rest/getStaffDropdowns/' + userId,  httpOptions);
  }
  //for the second dropdown in the search case general page
  getSearchCaseGeneralsecondDropdownlist(LegalEntityCode:string):  Observable<Response> {
    const  httpOptions  =  {
      headers:  new  Headers({ 
        'Content-Type':  'application/json;charset=UTF-8',
      })
    };
    return  this.http.requestGet(environment.api  +  '/AOSKycModuleServer/aos/kycmodule/search/rest/searchcasegeneralSecondDropdown/'+LegalEntityCode,  httpOptions);
  }

  getSearchCaseGeneralFirstDropdownlist(LegalEntityCode:string): Observable<Response> {
    const httpOptions = {
      headers: new Headers({
        'Content-Type': 'application/json;charset=UTF-8',
      })
    };
    return this.http.requestGet(environment.api + '/AOSKycModuleServer/aos/kycmodule/search/rest/searchcasegeneralFirstDropdown/'+LegalEntityCode, httpOptions);
  }


  getGeneralCaseSearchList(request: searchmodel): Observable<Response> {
    const httpOptions = {
      headers: new Headers({
        'Content-Type': 'application/json;charset=UTF-8',
      })
    };
    return this.http.requestPost(environment.api + '/AOSKycModuleServer/aos/kycmodule/search/rest/searchcasegeneralListSearch', JSON.stringify(request), httpOptions);
  }
  bindDDL(request: searchmodel): Observable<Response> {
    const httpOptions = {
      headers: new Headers({
        'Content-Type': 'application/json;charset=UTF-8',
      })
    };
    return this.http.requestPost(environment.api + '/AOSKycModuleServer/aos/kycmodule/search/rest/bindDDL', JSON.stringify(request), httpOptions);
  }

  getSearchCaseStatusDropdown() : Observable<Response> {
    const httpOptions = {
      headers: new Headers({
        'Content-Type': 'application/json;charset=UTF-8',
      })
    };
    return this.http.requestGet(environment.api + '/AOSKycModuleServer/aos/kycmodule/tools/rest/searchpweb/getstatus', httpOptions);
  }

  getPWEBSearchCases(finarg : string) : Observable<Response> {
    const httpOptions = {
      headers: new Headers({
        'Content-Type': 'application/json;charset=UTF-8',
      })
    };
    return this.http.requestGet(environment.api + '/AOSKycModuleServer/aos/kycmodule/tools/rest/searchpweb/getPWEBCases' + '/' +finarg, httpOptions);
  }
  recallCapability(caseID: string ,oneBankId : string): Observable<Response> {
    const httpOptions = {
      headers: new Headers({
        'Content-Type': 'application/json;charset=UTF-8',
      })
    };
    return this.http.requestPost(environment.api +'/AOSKycModuleServer/aos/kycmodule/kyccase/caseRecallCapability/'+caseID+'/'+oneBankId,httpOptions);
  } 

  getLRMSearch(legalEntityCode: string,onebankName:string): Observable<Response> {
    const httpOptions = {
      headers: new Headers({
        'Content-Type': 'application/json;charset=UTF-8',
        'onBlurEvent':'False'
      })
    };
    return this.http.requestGet(environment.api + '/AOSKycModuleServer/aos/kycmodule/search/rest/LRMSearch/legalEntityCode/' + legalEntityCode+'/onebankName/'+ onebankName, httpOptions);
  }

  getdotNetURL(legalentitycode): any {
    console.log('getdotNetURL, legalentitycode : ' + legalentitycode);
    return this.http.requestGet(environment.api + '/AOSKycModuleServer/aos/kycmodule/session/getNETContext', {params: {'LegalEntityCode': legalentitycode}});
  }

  isDotNetCase(caseID: string): Observable<Response> {
    const httpOptions = {
      headers: new Headers({
        'Content-Type': 'application/json;charset=UTF-8'
      })
    };
    return this.http.requestGet(environment.api +'/AOSKycModuleServer/aos/kycmodule/search/rest/isDotNetCase/'+caseID,httpOptions);
  } 
  
}

