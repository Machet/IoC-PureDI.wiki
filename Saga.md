```C#
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace DDD.Example
{
    public class LeaveApprovalSaga :
              IDomainEventHandler<LeaveApprovedByHR>,
              IDomainEventHandler<LeaveApprovedByManager>

    {
        private ILeaveApprovalRepository _repository;

        public LeaveApprovalSaga(ILeaveApprovalRepository repository)
        {
            _repository = repository;
        }

        public void Handle(LeaveApprovedByHR @event)
        {
            LeaveApprovalData data = _repository.GetOrCreateLeaveApprovalDataFor(@event.EmployeeName)
            data.HrDecision(@event.Approved);
            Process(data);
        }

        public void Handle(LeaveApprovedByManager message)
        {
            LeaveApprovalData data = _repository.GetOrCreateLeaveApprovalDataFor(@event.EmployeeName)
            data.ManagerDecision(@event.Approved);
            Process(data);
        }

        private void Process(LeaveApprovalData data)
        {
            if (!data.HasBeenReviewedByAllParties)
            {
                return;
            }

            if (data.HasBeenApproved)
            {
                DomainBus.Current.Raise(new LeaveApproved(employeeName));
            }
            else
            {
                DomainBus.Current.Raise(new LeaveRejected(employeeName));
            }
        }
    }
}

```