def getVmResource(url,type='VirtualMachine'):
    token = getVropsToken(url)
    res = requests.get(
        url = 'https://{}/suite-api/api/adapterkinds/VMware/resourcekinds/{}/resources'.format(url,type),
        headers = {'accept':'application/json', 'Authorization':'vRealizeOpsToken {}'.format(token)},
        params = {'page':0, 'pageSize':10000,'_no_links':'true'},
        verify = False
    ).json()['resourceList']

    vm_name = [vm['resourceKey']['name'] for vm in res]
    ops_id = [vm['identifier'] for vm in res]
    health = [vm['resourceHealth'] for vm in res]
    vm_id = sum([[k['value'] for k in r['resourceKey']['resourceIdentifiers'] if k['identifierType']['name']=='VMEntityObjectID'] for r in res],[])

    df = pd.DataFrame(zip(ops_id, vm_name, health,vm_id),columns=['id','host','health','host_id'])
    if type=='VirtualMachine':
        df = df[df['health']!='kk'][['id','host','host_id']].reset_index(drop=True)
    else :
        df = df[['id', 'host', 'host_id']].reset_index(drop=True)

    return df

    위 코드 페이징 처리 아래처럼 해도 똑같이 반환 돼?

    def getVmResource(url,type='VirtualMachine'):
    token = getVropsToken(url)
    page = 0
    page_size = 10000
    res = []

    while True:
        res_data = requests.get(
            url = 'https://{}/suite-api/api/adapterkinds/VMware/resourcekinds/{}/resources'.format(url,type),
            headers = {'accept':'application/json', 'Authorization':'vRealizeOpsToken {}'.format(token)},
            params = {'page':page, 'pageSize':page_size,'_no_links':'true'},
            verify = False
        ).json()['resourceList']
        res.extend(res_data)

        if len(res_data) < page_size:
            break
        page += 1


    vm_name = [vm['resourceKey']['name'] for vm in res]
    ops_id = [vm['identifier'] for vm in res]
    health = [vm['resourceHealth'] for vm in res]
    vm_id = sum([[k['value'] for k in r['resourceKey']['resourceIdentifiers'] if k['identifierType']['name']=='VMEntityObjectID'] for r in res],[])

    df = pd.DataFrame(zip(ops_id, vm_name, health,vm_id),columns=['id','host','health','host_id'])
    if type=='VirtualMachine':
        df = df[df['health']!='kk'][['id','host','host_id']].reset_index(drop=True)
    else :
        df = df[['id', 'host', 'host_id']].reset_index(drop=True)

    return df
