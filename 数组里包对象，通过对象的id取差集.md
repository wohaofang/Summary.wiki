```
   _this.moreReward = []
              let arr = []
              _this.lastList.completeConditionVOS.map((v, index) => {
                let obj = {}
                obj.rewardPoint = 0
                obj.completeCondition = v.completeCondition
                obj.completeConditionDesc = v.completeConditionDesc
                // console.log('obj', obj)
                // _this.moreReward.push(obj)
                arr.push(obj)
              })

              // 取差集  !!!
             let arr1 = _this.lastList.completeConditionVOS.map(v => `${v.completeCondition}`)
             let arr2 = JSON.parse(_this.formValidate.rewardCondition).map(v => `${v.completeCondition}`)
             let arr3 = arr1.filter(v => !arr2.includes(v))
            //  
            let arr4 = []
            arr3.forEach(v => {
              arr4 = [...arr4, arr.find(vv => `${vv.completeCondition}` === `${v}`)]
            })

              _this.moreReward = [...arr4, ...JSON.parse(_this.formValidate.rewardCondition)]
```