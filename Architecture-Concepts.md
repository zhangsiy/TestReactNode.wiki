### Backends for Frontends (BFF)
* Different clients might have different requirements on the immediate backing API
  * E.g. Mobile vs Web: call pattern, payload, data entry vs barcode scan, etc.
* Aiming at generalized 1 backend to serve all frontends would likely result in bloated design due to taking care of too many different perspectives
* BFF promotes separation of concern, and asks to build backend API optimized for 1 specific front-end, while orchestrating lower level micro services. 
* People may worry about the promotion of duplication of code, but this is ok and should be expected while gaining the benefit of service independence
* Ways to get code sharing where apporpriate
  * Publish library: Bad idea. Prime source of coupling. Locked on language/tech choice.
  * Spinning up new micro service: Better idea. Need to justify based on DDD whether there is a need of such notion in domain.
  * Bring orchestrations up: where appropriate based on DDD and not specific client/front-end needs. So that logic in first tier API for orchestration and data aggregation can be reduced. 
* Reference: [Sam Newman's Blog](https://samnewman.io/patterns/architectural/bff/)
 